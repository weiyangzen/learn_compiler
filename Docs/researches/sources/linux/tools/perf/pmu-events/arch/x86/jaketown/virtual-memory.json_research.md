# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/virtual-memory.json

## Purpose

This file defines 16 Jaketown core PMU events related to virtual memory translation. It covers DTLB load misses, DTLB store misses, ITLB misses, TLB flushes, and extended page table walk cycles.

Unlike the uncore files in this work item, these records do not carry `Unit` or `PerPkg` fields. They describe core events that perf can expose as named aliases for measuring page-walk pressure, second-level TLB hits, page miss handler occupancy, instruction TLB flushes, and virtualization-related EPT walk cost.

## Important APIs/Data Structures

The file is a JSON array of event records with these key fields:

- `EventName`: perf alias, such as `DTLB_LOAD_MISSES.MISS_CAUSES_A_WALK`, `DTLB_STORE_MISSES.WALK_DURATION`, `ITLB_MISSES.STLB_HIT`, `EPT.WALK_CYCLES`, and `TLB_FLUSH.STLB_ANY`.
- `EventCode`: core PMU event select values including `0x08`, `0x49`, `0x4F`, `0xAE`, `0x85`, and `0xBD`.
- `UMask`: subevent selector distinguishing miss causes, STLB hits, completed walks, walk duration, flush type, and EPT walk cycles.
- `Counter`: always `0,1,2,3`.
- `SampleAfterValue`: default sampling period. Most count-style events use `100003` or `100007`; walk-duration events use `2000003`.
- `BriefDescription` and optional `PublicDescription`: user-facing descriptions.

Event families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.ITLB_FLUSH`, `TLB_FLUSH.*`, and `EPT.WALK_CYCLES`.

## Control Flow

The file is declarative. Perf's processing path is:

1. Parse the JSON event array.
2. Register each `EventName` as an alias for the matching Jaketown core PMU event.
3. Encode `EventCode` and `UMask` into the raw event selector.
4. Preserve `SampleAfterValue` for sampling defaults.
5. Use descriptions in `perf list` and event help output.

The `.MISS_CAUSES_A_WALK`, `.STLB_HIT`, `.WALK_COMPLETED`, and `.WALK_DURATION` suffixes are separate aliases for different masks over the same load, store, or instruction TLB base event.

## Dependencies

This file depends on perf's core PMU JSON schema and on Jaketown-compatible core PMU event encodings for DTLB, ITLB, TLB flush, and EPT events.

The data assumes hardware support for first-level TLB, second-level TLB, page miss handler cycle accounting, instruction TLB flush accounting, and extended page table walking in virtualized environments.

## Integration Points

The aliases integrate into perf's architecture/model event map for Jaketown. Users can select them in `perf stat`, `perf record`, or event listing paths to measure virtual-memory translation behavior.

This file complements `uncore-memory.json`: TLB walk events explain why a workload may issue additional memory references for page tables. It also complements power and interconnect data when translation overhead causes broader stalls or memory traffic.

## Risks

The file has no `Unit` or `PerPkg` fields, which is intentional for core events but different from the uncore files. A consumer that assumes every Jaketown event has a unit would mishandle this file.

`WALK_DURATION` events count cycles while the page miss handler is busy, not completed walks. They should not be interpreted as walk counts without pairing them with completed-walk events.

`STLB_HIT` events count misses in the first TLB level that hit the second-level TLB and avoid page walks. These are translation penalties but not page-walk events.

`EPT.WALK_CYCLES` is virtualization-specific. On non-virtualized workloads it may not provide useful signal.

## Test/Build Signals

The file parses with `jq`, contains 16 records, has no `Unit` values, and all events are marked for counters `0,1,2,3`.

Build validation should check generated aliases for representative events from each family: `DTLB_LOAD_MISSES.WALK_COMPLETED`, `DTLB_STORE_MISSES.WALK_DURATION`, `ITLB_MISSES.STLB_HIT`, `ITLB.ITLB_FLUSH`, `TLB_FLUSH.STLB_ANY`, and `EPT.WALK_CYCLES`.

Runtime smoke tests on matching hardware should verify that count-style events and higher-period duration events can be opened, and that `SampleAfterValue` is preserved for sampling workflows.
