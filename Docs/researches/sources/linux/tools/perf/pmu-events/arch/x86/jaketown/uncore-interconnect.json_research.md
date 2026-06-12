# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/uncore-interconnect.json

## Purpose

This file is a perf PMU event table for Jaketown x86 uncore interconnect monitoring. It defines 207 JSON event records covering IRP, QPI, R3QPI, and UBOX units, with event names, select codes, unit masks, counter constraints, package scope, and human-facing descriptions used by perf's PMU events tooling.

The event set is aimed at measuring package-level interconnect behavior: IRP queue occupancy and transactions, QPI link traffic and stalls, R3 ring/QPI credit flow, and UBOX message/control events. It is metadata rather than executable code, but the schema is part of perf's generated event database contract.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Important fields are:

- `EventName`: canonical perf event alias, such as `UNC_I_CACHE_READ_OCCUPANCY.ANY`, `UNC_Q_TxL_FLITS_G1.HOM_REQ`, `UNC_R3_RING_AD_USED.CW_EVEN`, and `UNC_U_EVENT_MSG.MSI_RCVD`.
- `EventCode`: hardware event select value where applicable. Some clock events, such as `UNC_I_CLOCKTICKS`, `UNC_Q_CLOCKTICKS`, `UNC_R3_CLOCKTICKS`, and `UNC_U_CLOCKTICKS`, omit it.
- `UMask`: subevent selector for grouped events, for example message class, ring direction, flit type, credit class, or filter match variant.
- `Counter`: legal counter set. Values vary across the file (`0`, `0,1`, `0,1,2`, `0,1,2,3`), so consumers must preserve these constraints.
- `Unit`: uncore PMU unit selector. This file uses `IRP`, `QPI`, `R3QPI`, and `UBOX`.
- `PerPkg`: always `1`, marking package-scoped uncore events.
- `BriefDescription` and `PublicDescription`: user-facing text for `perf list` and generated documentation.

Important event families include `UNC_I_*` for IRP read/write ownership, ingress, egress, tickle, transaction, and ordering events; `UNC_Q_*` for QPI link power, flits, credits, occupancy, CRC, stalls, and direct-to-core behavior; `UNC_R3_*` for R3 ring and virtual-network credit tracking; and `UNC_U_*` for UBOX events, messages, locks, filters, and U2C notifications.

## Control Flow

There is no runtime control flow in the file. Perf's build and runtime flow treats each array entry as declarative data:

1. Parse the JSON array.
2. For each object, register an event alias under the Jaketown architecture/model event map.
3. Use `Unit` to bind the alias to the correct uncore PMU type.
4. Use `EventCode` and `UMask` to form the raw hardware event encoding.
5. Use `Counter` to restrict scheduling to hardware counters that can count that event.
6. Display `BriefDescription` and `PublicDescription` in event listings and help output.

Grouped suffixes in `EventName`, such as `.DRS`, `.HOM`, `.NDR`, `.SNP`, `.CW_EVEN`, or `.BGF_DRS`, are not procedural branches; they are separate event aliases that share base hardware events and differ by masks.

## Dependencies

This file depends on perf's pmu-events JSON schema conventions and on the Jaketown uncore PMU units named in `Unit`. It also depends on the surrounding architecture event-map machinery to associate the file with the correct CPU model.

Hardware dependencies are implicit in the event names and descriptions: IRP queues, QPI receive/transmit links, R3 ring stops, virtual network credits, and UBOX package control paths must exist and expose compatible event selects.

## Integration Points

The main integration point is perf's generated PMU event table. `perf list` can surface these aliases, and `perf stat` or similar tools can encode them against the relevant uncore PMU when running on matching Jaketown systems.

The file also integrates conceptually with other Jaketown PMU event JSON files: memory controller events can explain DRAM-side pressure, I/O events can explain PCIe/ring traffic, and power events can explain package management behavior. This file is the broad interconnect layer tying those subsystems together.

## Risks

The file is large and contains many closely related aliases. The primary risk is an incorrect `UMask`, `EventCode`, `Counter`, or `Unit` on one alias silently producing misleading measurements while the JSON remains syntactically valid.

Several descriptions define occupancy accumulators and cycle counts. Users must combine them with inserts, transactions, or clock events correctly to derive averages; raw occupancy values are not standalone counts of completed work.

The `Counter` constraints vary by family. Treating all events as schedulable on all four counters would be wrong for events limited to counter `0`, `0,1`, or `0,1,2`.

Some public descriptions contain spelling or wording issues from the source metadata. These are not parse risks, but they can make generated user documentation less clear.

## Test/Build Signals

The file parses as JSON with `jq`. A useful build signal is successful perf pmu-events generation for the Jaketown map without schema errors.

Runtime smoke signals would include `perf list` showing representative aliases from all four units (`UNC_I_CLOCKTICKS`, `UNC_Q_CLOCKTICKS`, `UNC_R3_CLOCKTICKS`, `UNC_U_CLOCKTICKS`) and `perf stat` accepting simple clock or flit aliases on supported hardware. Counter scheduling tests should include restricted events such as counter-0-only aliases as well as events with `0,1,2,3`.
