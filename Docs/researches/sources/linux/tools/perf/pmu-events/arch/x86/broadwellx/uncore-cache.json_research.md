# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-cache.json

## Purpose

This file is a Broadwell-X perf PMU event table for uncore cache-related monitoring. It defines JSON event descriptors consumed by Linux perf's pmu-events tooling so users can refer to named Broadwell-X uncore events instead of manually programming raw event codes, unit masks, and box filters.

The table focuses on the Broadwell-X CBOX and HA units. CBOX entries cover LLC references, LLC misses, LLC lookups, LLC victims, TOR inserts and occupancy, ring traffic, queue occupancy, retry/starvation conditions, and CBOX transmit/receive paths. HA entries cover home-agent request, snoop, directory, ring, tracker, memory-controller, and credit/stall activity. All 399 entries are package-scoped through `"PerPkg": "1"`.

## Important APIs and Data Structures

The file is a JSON array of event objects. There are no functions or executable control structures; the data contract is the perf PMU event schema used by the pmu-events build scripts and runtime event lookup code.

Important object fields are:

- `EventName`: the public perf event identifier, such as `LLC_MISSES.DATA_READ`, `UNC_C_TOR_INSERTS.MISS_OPCODE`, or `UNC_H_REQUESTS.READS`.
- `BriefDescription`: short user-facing description for event listing and quick help.
- `PublicDescription`: longer explanatory text for many events, often including programming constraints or hardware semantics.
- `Unit`: the uncore PMU block, either `CBOX` or `HA` in this file.
- `EventCode`: the hardware event select value. Two clocktick events omit this field.
- `UMask`: the subevent mask. Twelve events omit this field where the event is not mask-qualified.
- `Counter`: allowed counter indexes. Most entries use `0,1,2,3`; some occupancy or special events are limited to `0`, `0,1`, or `0,1,2`.
- `Filter`: optional extra filter programming, such as `filter_opc=0x182`, `filter_tid=0x3e`, `filter_nc=1`, or `filter_state=0x1`.
- `ScaleUnit`: optional measurement scale, commonly `64Bytes` for cache-line-oriented events.
- `PerPkg`: package aggregation flag; every entry in this table has value `1`.

The table's event names form logical groups by prefix. The largest CBOX groups are `UNC_C_TOR_OCCUPANCY`, `UNC_C_TOR_INSERTS`, `LLC_MISSES`, ring usage groups, retry groups, and LLC lookup/victim groups. The largest HA groups are `UNC_H_HITME_HIT`, `UNC_H_HITME_LOOKUP`, `UNC_H_HITME_HIT_PV_BITS_SET`, `UNC_H_REQUESTS`, snoop response groups, TAD request groups, and HA ring/credit groups.

## Control Flow

At runtime this file participates in perf's data-driven event resolution flow:

1. The pmu-events generation tooling reads the architecture/model JSON tables for x86 Broadwell-X.
2. Each JSON object is validated and transformed into generated perf event metadata.
3. When a user lists or selects a named event, perf matches `EventName` and `Unit` to the appropriate uncore PMU.
4. Perf programs the selected unit with `EventCode`, `UMask`, counter constraints, and any `Filter` terms required by the descriptor.
5. The resulting counters report package-level uncore activity because the descriptors are marked `PerPkg`.

There is no internal branching in this source file. The only "control" behavior is declarative: optional fields change how perf can program the event. For example, `LLC_MISSES.DATA_READ` derives from `UNC_C_TOR_INSERTS.MISS_OPCODE` and requires an opcode filter of `filter_opc=0x182`; `UNC_C_LLC_LOOKUP.ANY` includes `filter_state=0x1` and has public text warning that state selection and umask bit 0 are required for useful counts.

## Dependencies

The file depends on the Linux perf pmu-events JSON schema and Broadwell-X uncore hardware definitions. Its values must align with the hardware PMON programming model for CBOX and HA units, including event select codes, unit masks, opcode filters, target-id filters, non-coherent filters, state filters, and counter availability.

The descriptors also depend on naming conventions shared with adjacent perf PMU tables:

- `UNC_C_*` names describe CBOX uncore events.
- `UNC_H_*` names describe HA uncore events.
- `LLC_MISSES.*` and `LLC_REFERENCES.*` are higher-level named aliases built from lower-level CBOX TOR insert events plus opcode filters.

Consumers of this table need JSON parser support, perf's event-table generator, and an environment where Broadwell-X uncore PMUs are recognized by the kernel/perf stack.

## Integration Points

The main integration point is Linux perf's pmu-events pipeline under `tools/perf/pmu-events`. During build, this JSON table is folded into generated event maps for the Broadwell-X CPU model. At runtime, perf uses those maps for commands such as event listing, stat collection, and record/report workflows that accept named events.

The `Unit` field connects each event to the uncore PMU instance family, while `Counter` constrains scheduling to counters supported by that hardware event. `Filter` values integrate with perf's uncore filter parser and with model-specific PMON filter registers such as opcode, NID, TID, non-coherent, and state fields. `ScaleUnit` gives perf enough metadata to present cache-line-sized events as byte-scaled metrics where appropriate.

The file also serves as documentation for users and maintainers. The long descriptions preserve hardware caveats, such as TOR opcode matching, LLC lookup state matching, counter-0 occupancy limitations, and Broadwell-X ring-direction polarity differences.

## Risks

The largest risk is silent measurement error from incorrect hardware encodings. A wrong `EventCode`, `UMask`, `Filter`, `Counter`, or `Unit` value can produce valid-looking perf output that measures the wrong condition or cannot be scheduled on the intended counter.

Several events have non-obvious constraints embedded only in descriptions. LLC lookup events require specific state/umask programming to avoid counting nothing. Occupancy events may be constrained to counter 0. Ring direction descriptions depend on Broadwell-X topology and can be misinterpreted because "up" and "down" map differently depending on which side of the ring a CBOX is on.

Alias events such as `LLC_MISSES.*` and `LLC_REFERENCES.*` depend on opcode filters. If perf's filter parser, the generated map, or the uncore PMU driver mishandles one filter term, the alias can become misleading while still appearing syntactically valid.

Schema drift is another risk. Because some entries intentionally omit `EventCode`, `UMask`, `Filter`, or `ScaleUnit`, validators and report tooling must distinguish acceptable optional fields from accidental omissions.

## Test and Build Signals

A direct JSON syntax check succeeds with:

```sh
python3 -m json.tool sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/uncore-cache.json >/dev/null
```

The parsed file contains 399 event objects, all with `PerPkg` set to `1`. The unit distribution is 179 `CBOX` entries and 220 `HA` entries. The observed schema keys are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `Filter`, `PerPkg`, `PublicDescription`, `ScaleUnit`, `UMask`, and `Unit`.

Useful build validation signals for future changes are:

- JSON parsing succeeds without trailing commas or malformed strings.
- Perf pmu-events generation accepts the table without schema errors.
- Event names remain unique within the generated Broadwell-X event map.
- Counter constraints remain compatible with the specified uncore PMU unit.
- Filter-bearing events still produce valid perf encodings for opcode, NID, TID, state, and non-coherent filters.
- Hardware or emulator smoke tests can list representative events such as `LLC_MISSES.DATA_READ`, `UNC_C_TOR_INSERTS.MISS_OPCODE`, and `UNC_H_REQUESTS.READS` through perf on a Broadwell-X-capable environment.
