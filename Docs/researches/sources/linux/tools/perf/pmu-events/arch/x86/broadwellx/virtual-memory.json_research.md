# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/virtual-memory.json

## Purpose

This file is the Broadwell-X perf PMU event table for core virtual-memory and translation events. It defines named events for DTLB load misses, DTLB store misses, ITLB misses, STLB hits, page-walk completion and duration, page-walker loads by cache level, EPT walk cycles, ITLB flushes, and TLB flushes.

The file is structured JSON metadata, not executable code. Perf uses it to translate names such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K`, `ITLB_MISSES.STLB_HIT`, `PAGE_WALKER_LOADS.DTLB_MEMORY`, and `TLB_FLUSH.STLB_ANY` into Broadwell-X core PMU event codes, masks, sampling defaults, and errata notes.

## Important APIs and Data Structures

The file is a JSON array with 38 event objects. Every record has `EventName`, `BriefDescription`, `Counter`, `EventCode`, `UMask`, and `SampleAfterValue`.

Important fields are:

- `EventName`: perf-visible event name, grouped into DTLB, ITLB, EPT, page-walker, and TLB-flush families.
- `EventCode`: core PMU event selector, such as `0x08` for DTLB load misses, `0x49` for DTLB store misses, `0x85` for ITLB misses, `0xBC` for page-walker loads, and `0xBD` for TLB flushes.
- `UMask`: subevent selector for page size, STLB hit class, walk duration, walker load source, or flush type.
- `Counter`: always `0,1,2,3`, so all events are schedulable on the general-purpose core counters.
- `SampleAfterValue`: default sampling threshold, present on every record.
- `Errata`: present on 25 records, either `BDM69` or `BDM69, BDM98`.
- `PublicDescription`: present on 19 records, providing page-size and fault semantics for page walks.

Event-family counts are 9 `DTLB_LOAD_MISSES`, 9 `DTLB_STORE_MISSES`, 9 `ITLB_MISSES`, 7 `PAGE_WALKER_LOADS`, 2 `TLB_FLUSH`, 1 `EPT`, and 1 `ITLB`.

## Control Flow

There is no code-level control flow. The runtime path is perf's normal event lookup and programming flow:

1. The pmu-events tooling parses this Broadwell-X virtual-memory table.
2. Records are transformed into generated core PMU event metadata.
3. A perf command resolves an event name to a descriptor.
4. Perf programs a general-purpose counter using `EventCode`, `UMask`, and the allowed counter set.
5. When sampling, perf uses `SampleAfterValue` as the default period.

The data groups related conditions by shared event code. DTLB load miss events all use `0x08`; DTLB store miss events use `0x49`; ITLB miss events use `0x85`. Within each family, masks distinguish STLB hits, misses that cause walks, completed walks by page size, and walk duration. `PAGE_WALKER_LOADS` uses `0xBC` with masks that separate DTLB/ITLB and L1/L2/L3/memory sources.

## Dependencies

This file depends on the Linux perf pmu-events schema for core events and on Broadwell-X PMU semantics for virtual-memory event encodings. The errata identifiers `BDM69` and `BDM98` depend on Broadwell-X documentation and should remain attached to affected events.

It depends on perf carrying `SampleAfterValue` into sampling metadata and accepting string-valued numeric fields. Unlike the uncore files in this work item, this table does not use `Unit` or `PerPkg`; these are core PMU events rather than package-scoped uncore events.

## Integration Points

The table integrates with the Broadwell-X x86 PMU event database under `tools/perf/pmu-events`. `perf list` can expose these event names and descriptions, while `perf stat` and `perf record` can use them for translation, page-walk, and TLB analysis on matching processors.

`EventName` stability matters because users and scripts may refer directly to these names. `SampleAfterValue` integrates with default sampling behavior. `Errata` text is surfaced as metadata so users and maintainers know which events have Broadwell-X caveats.

The file complements memory and pipeline event tables: it focuses on address-translation behavior, not memory-controller traffic or pipeline stalls, although page-walk costs can be interpreted alongside those other event topics.

## Risks

The highest risk is losing errata context. Twenty-five of the 38 events carry errata, and page-walker-load events carry both `BDM69` and `BDM98`. Removing those fields would make affected measurements look cleaner than the hardware documentation supports.

Several public descriptions appear copy-pasted across DTLB and ITLB families and mention store/load wording inconsistently. Maintainers should be careful when editing descriptions so they do not accidentally encode a semantic change or hide an existing documentation mismatch.

The family structure is mask-sensitive. For example, `WALK_COMPLETED` uses mask `0xe`, while individual page-size variants use `0x8`, `0x4`, and `0x2`; `WALK_DURATION` uses `0x10`; STLB hit variants use `0x60`, `0x40`, and `0x20`. Small mask changes can turn a valid event into a different virtual-memory condition.

Because all counters are `0,1,2,3`, schema validation alone will not catch semantic mistakes in event codes, masks, sampling periods, or errata placement.

## Test and Build Signals

`jq empty sources/linux/tools/perf/pmu-events/arch/x86/broadwellx/virtual-memory.json` succeeds, confirming JSON syntax.

Structural signals from the current file:

- 38 event objects.
- 38 records with `EventName`, `BriefDescription`, `Counter`, `EventCode`, `UMask`, and `SampleAfterValue`.
- 19 records with `PublicDescription`.
- 25 records with `Errata`.
- 18 records tagged `BDM69`.
- 7 records tagged `BDM69, BDM98`.
- All records use `Counter: 0,1,2,3`.

Future validation should include JSON parsing, perf pmu-events generation, checking event-family counts, preserving sampling defaults, and verifying errata-bearing records remain attached to the same event names.
