# facts-design

The facts family lets the operator of many hosts answer "what does this
host have" and "which hosts have this package or this disk" without
connecting to a host. For that, it collects facts on each host and keeps
them in one place. A fact here is something a program can read on a host
about that host: its hardware, its OS, its packages. The family is designed
for tens of thousands of hosts, up to a hundred thousand.

What a person decides and writes in a ledger, such as an asset number or
the plan of which host gets which IP address, is not a fact in this sense,
and the family does not keep it: it cannot be read on the host.

This document is for a reader who meets the facts family for the first
time. It explains why the family is built the way it is, what each person
involved does, and what that person needs to know to do it. It does not
explain how the parts are implemented: that is in the README and the code
of each repository.

## Why collecting and using are separate

The question an operator of hosts asks often is "which hosts have this
value": a vulnerable package, a kernel, a BIOS version, a disk model, the
serial of a memory module. Two other questions are what one host has, in
full, and which hosts have stopped sending their facts. Programs need the
same facts too; a vulnerability scan is one.

The facts these questions need come from more than one source. Hardware
and OS facts are read from the kernel. The list of packages is read from
dpkg on some hosts and from rpm on others. The facts also serve more than
one purpose: a person searches them on a page, and a scanner looks for
vulnerabilities in them.

If each purpose had its own way of collecting, a new purpose would mean
writing the collecting for every source it needs, and a new source would
mean adding its collecting to every purpose that needs it. The facts family
separates collecting from using so that neither happens. The figure shows
both cases.

![Collecting and using: combined, and separated](separation.svg)

A part that collects is written for one source, and all such parts print
their facts in one form. A part that uses is written for one purpose, and
reads the facts that are kept. Adding a part that collects requires no
change to the parts that use, and the reverse. Only the parts that collect
run on the hosts; the parts that use do not connect to them.

## The parts and the two contracts

![The facts family](architecture.svg)

The figure runs from top to bottom in the order the facts are handed on.
A part that collects facts is a producer, the part that keeps them is
facts-inventory, and a part that reads and uses them is a consumer. Between
the parts are two agreements on the form of what is handed on, which this
document calls contracts: the record contract and the HTTP API contract.
The next section follows the figure from the top, with one host.

## One host's facts, from collected to used

hostfacts is a producer. Run on the host `node01`, it prints lines like
this one:

```
{"kind":"dmi","kind_version":1,"host":"node01","machine_id":"0123456789abcdef0123456789abcdef","generated_at":"2026-12-01T10:26:31Z","producer":"hostfacts","producer_version":"1.2.3","data":{...}}
```

Each line is a record: one kind of facts about one host. `kind` names the
kind, and `dmi` in this record is the serials of the system and its board.
The facts themselves are in `data`, whose shape the producer of the kind
decides and publishes in its repository. `kind_version` is the version of
that shape: within one version `data` only gains properties, and a change
that would break a reader raises it. `machine_id` is the content of the
host's `/etc/machine-id`, and tells which host the record is about. The
properties other than `data` mean the same in the records of every
producer. The record contract is the agreement on these properties.

hostfacts prints one record for each kind, about the hardware and the OS.
hostfacts-dpkg, another producer, run on the same host prints one record
of the kind `dpkg`, with the list of packages in its `data`. The records of
both producers have the same `machine_id`, so they are kept as facts of the
same host. Adding a producer therefore adds to the facts kept about a
host.

The operator of the host sends these records to facts-inventory over HTTP.
facts-inventory keeps the newest record of each kind from each producer
for each host, unchanged.

The kept records are read through the HTTP API of facts-inventory. The
HTTP API contract is the agreement on this API. facts-ui, a consumer, uses
it to show the hosts that have a typed string as a value: `openssh-server`
gives the hosts whose list of packages has it, and the serial of a memory
module gives the host that module is in. facts-trivy-sbom, another
consumer, reads the packages of the hosts through the same API and
converts them to SBOMs, files that Trivy, a vulnerability scanner, reads.
Neither consumer connects to a host.

## What each person needs to know

Producers and consumers are added later, by different people. So the
writer of a part needs to know only this about the other parts: the two
contracts and, for a consumer, the shape of `data` of the kinds it reads.

The limit is there because the inside of a part changes whenever its
writer sees fit. Something written with the inside of another part in mind
becomes wrong when that inside changes. The person who changed it does not
know that something relied on it, and the person who relied on it does not
know that it changed, so the error has little chance of being noticed. The
contracts and the shape of `data` change only by rules, which
[Replacing a part with a newer one](#replacing-a-part-with-a-newer-one)
explains.

| Who | Does | Needs to know |
|---|---|---|
| The writer of a producer | writes a part that reads a source and prints records | the source, the record contract |
| The writer of a consumer | writes a part that reads records through the HTTP API and uses them for a purpose | the HTTP API contract, the record contract, the shape of `data` of the kinds it reads |
| The operator of the hosts | installs producers on the hosts and sends their records to facts-inventory | how to run the producers, where to send |
| Whoever runs facts-inventory | prepares a database and starts facts-inventory | how to prepare the database, how to start facts-inventory |
| A user of facts-ui | types a string to search for, and opens the page of a host | nothing |

Nothing in the right column is how another part is implemented. The writer
of a producer needs to know neither how facts-inventory keeps the records
nor which consumer reads them for what purpose.

Adding a part changes nothing for the others. When someone writes a
producer for a new kind and its records are sent, facts-inventory and
facts-ui, unchanged, keep them, search their string values and show them
on the page of the host. Whoever runs facts-inventory starts it the same
way as before.

## Where kind-specific work is done

facts-inventory and facts-ui do nothing that is specific to one kind. They
keep, search and show the records of every kind in the same way, from the
structure of the JSON alone. Work that depends on what the values in
`data` mean belongs in a consumer for that kind.

They are kept free of kind-specific work because such work in
facts-inventory or facts-ui would mean changing these parts every time a
kind is added. The person who changes them is not always the writer of
that kind's producer, and has to find out anew what the values in `data`
mean.

The figure shows, for the records of the kind `dpkg`, which parts do work
specific to that kind.

![The parts that do work specific to the kind dpkg](kinds.svg)

Converting a list of packages to an SBOM is an example. It requires knowing
how package names and versions are written. That is in neither
facts-inventory nor facts-ui; it is in facts-trivy-sbom, a consumer.
Someone who wants to use the meaning of the values in `data` for another
purpose writes a consumer for that purpose in the same way.

## What a producer does and does not do

A producer prints the facts it read, and no judgment of them. hostfacts,
for example, prints the number of memory errors as a number and does not
print whether the memory is broken: how many errors make a module count as
broken depends on who uses the number. Someone who needs the judgment
writes a consumer that makes it.

A producer also does not send or keep what it prints. Sending is set up by
the operator of the hosts, because when to send, and with what, depends on
how the hosts are operated. facts-inventory receives records in an HTTP
POST, so any HTTP client a host has can send them.
[facts-sandbox](https://github.com/zinrai/facts-sandbox), which stands the
facts family up on one host to try it, shows one way of sending.

## Replacing a part with a newer one

The parts of the facts family are meant to stay in use for ten years or
more. Over that time each part is replaced with a newer one many times, by
different people at different times, and they cannot all be replaced at
once. So a part that has been replaced has to go on working with the parts
that have not. Three rules for changing a contract see to that:

1. What a contract has stays, and keeps its meaning. This holds for the
   properties of a record, and for the paths, the parameters and the
   properties of the HTTP API.
2. Anything added is optional.
3. The reader of a record, or of an answer of the HTTP API, ignores what
   it does not know.

The shape of `data` follows the same rules within a `kind_version`.

Say a newer producer adds a property to the `data` of its kind. An old
facts-inventory does not check `data`, so it receives the record, keeps it
with the added property in it, and gives it out. An old consumer that
follows the third rule ignores the added property and gives the result it
gave before. A newer consumer uses it.

![An added property passing old parts](compatibility.svg)

A change these rules do not allow is not made to what exists. It is added
beside it. For the HTTP API that is a new path beside the old ones. For
`data` it is a raised `kind_version`, and a consumer reads the versions it
was written for.

An old part therefore goes on working with what it knows, and does not get
what is new. A newer consumer that asks for an added path needs a
facts-inventory that has it, and the records of a raised `kind_version`
are read only by a consumer written for that version. In these two cases
the order of replacing matters. For everything the three rules allow, it
does not.

## Where the details are

- The record contract:
  [facts-record](https://github.com/zinrai/facts-record)
- The HTTP API contract, and how to run facts-inventory:
  [facts-inventory](https://github.com/zinrai/facts-inventory)
- Producers, each with the shape of `data` of its kinds:
  [hostfacts](https://github.com/zinrai/hostfacts),
  [hostfacts-dpkg](https://github.com/zinrai/hostfacts-dpkg),
  [hostfacts-rpm](https://github.com/zinrai/hostfacts-rpm)
- Consumers:
  [facts-ui](https://github.com/zinrai/facts-ui),
  [facts-trivy-sbom](https://github.com/zinrai/facts-trivy-sbom)
- Standing the whole up on one host to try it:
  [facts-sandbox](https://github.com/zinrai/facts-sandbox)

## License

This project is licensed under the [MIT License](./LICENSE).
