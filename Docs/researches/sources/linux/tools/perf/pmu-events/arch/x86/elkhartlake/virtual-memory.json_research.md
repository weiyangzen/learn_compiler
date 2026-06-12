# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/virtual-memory.json

## Purpose

This JSON file defines Elkhart Lake PMU events for TLB misses, page walks, EPT lookup behavior, ITLB fills, and retired memory uops involving DTLB misses. It supports virtual-memory and address-translation performance analysis.

The file contains 31 event records.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, and optional `PEBS` or `Data_LA`.

Key event families include `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `EPT.*`, `ITLB.*`, `ITLB_MISSES.*`, `LD_BLOCKS.DTLB_MISS`, and `MEM_UOPS_RETIRED.DTLB_MISS*`. The walk-completed variants distinguish 1G, 2M/4M, and 4K page sizes for load, store, and instruction translations.

## Control Flow

Perf's build tooling reads this file into generated PMU tables. At runtime, selecting a virtual-memory event programs the corresponding event code and umask on a generic counter. PEBS or data-address flags on retired memory-uop events enable more precise sampling behavior where supported.

The file itself is declarative. The practical analysis flow is usually drill-down: broad walk-pending or walk-completed events identify translation pressure, then page-size-specific or load/store/instruction variants isolate the source.

## Dependencies

This file depends on Elkhart Lake PMU definitions for DTLB, ITLB, STLB, page-walk, and EPT events. It depends on perf support for PEBS and data linear-address sampling where those fields are present.

It is related to `frontend.json` through instruction-side misses, to `memory.json` through page-split and memory-ordering behavior, and to `cache.json` through memory-bound instruction-fetch stall events.

## Integration Points

The records integrate with `perf list`, `perf stat -e`, and precise sampling workflows for memory operations involving DTLB misses. EPT events integrate with virtualization performance analysis, where nested address translation can create additional walk pressure.

The page-size-specific events integrate with tuning decisions such as huge-page adoption, memory layout changes, or virtualization configuration changes.

## Risks

Translation events can be misinterpreted if users mix pending cycles, completed walks, and retired uop counts as if they measure the same unit. Page-size variants depend on correct page-table configuration and may be zero for workloads that do not use the corresponding page size.

PEBS and `Data_LA` fields should be checked against hardware support before relying on precise address attribution. EPT events are relevant primarily under virtualization, so they may be unavailable or uninformative on non-virtualized workloads.

## Test/Build Signals

The file should parse as a 31-record JSON array. Build validation is successful pmu-events table generation. Runtime smoke tests include `perf stat -e DTLB_LOAD_MISSES.WALK_COMPLETED,ITLB_MISSES.WALK_COMPLETED` and, in virtualized environments, `perf stat -e EPT.WALK_PENDING`.
