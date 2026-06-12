# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/virtual-memory.json

## Purpose

This JSON file defines Silvermont virtual-memory PMU aliases for perf. It contains seven core events covering retired load DTLB misses and page-walk cycles or walk counts for data-side, instruction-side, and combined page walks.

## Important APIs/Data Structures

The file is a JSON array of event objects. Every entry includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`; page-walk count aliases also include `EdgeDetect`, and the retired DTLB miss load alias includes `PEBS`.

The key families are `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` and `PAGE_WALKS`. `PAGE_WALKS` variants distinguish total cycles, data-side cycles, instruction-side cycles, data-side walks, instruction-side walks, and combined walks.

## Control Flow

The file is declarative. Perf parses the JSON and exposes each `EventName` as a Silvermont core PMU alias. Runtime collection programs event code `0x04` for retired DTLB miss loads or `0x05` for page-walk events, with unit masks selecting data-side, instruction-side, or combined behavior.

`EdgeDetect: "1"` changes the meaning of selected page-walk aliases from cycle occupancy to completed-or-started walk events, so perf must preserve that field during event generation.

## Dependencies

The aliases depend on Silvermont core PMU support for `MEM_UOPS_RETIRED` and `PAGE_WALKS` encodings. They also rely on perf support for `EdgeDetect` and `PEBS` metadata in JSON event tables. Counter constraints are limited to `0,1`, matching Silvermont's generic counters.

## Integration Points

These events integrate with Silvermont memory, frontend, and cache analysis. Instruction-side page-walk cycles can explain fetch stalls, data-side walks can explain load-side latency, and `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` connects translation misses to retired load operations.

## Risks

Cycle aliases and walk-count aliases are not interchangeable. The edge-detected aliases count walk transitions, while cycle aliases count duration. The public descriptions say page walks imply TLB misses, but using cycle duration divided by walk count requires collecting compatible aliases over the same interval.

## Test/Build Signals

The file parses as valid JSON and contains seven entries. Build checks should verify that all three edge-detected page-walk aliases retain `EdgeDetect: "1"` and that the PEBS marker on `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` survives generation. Runtime smoke tests should verify `PAGE_WALKS.CYCLES`, `PAGE_WALKS.D_SIDE_WALKS`, `PAGE_WALKS.I_SIDE_WALKS`, and `MEM_UOPS_RETIRED.DTLB_MISS_LOADS` are listed and countable on Silvermont.
