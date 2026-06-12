# Research: sources/linux/tools/perf/pmu-events/arch/x86/clearwaterforest/pipeline.json

## Purpose

`pipeline.json` defines 15 Clearwater Forest core PMU aliases for retired branches, branch mispredictions, unhalted clocks, retired instructions, and topdown pipeline slots. It supplies the baseline pipeline and fixed-counter event names that perf users expect for core performance analysis.

## Important APIs/data structures

The file is a JSON array of event objects using fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. It contains programmable counter aliases, fixed counter aliases, and topdown slot counters.

Event families include `BR_INST_RETIRED.ALL_BRANCHES`, `BR_MISP_RETIRED.ALL_BRANCHES`, six `CPU_CLK_UNHALTED.*` variants, `INST_RETIRED.ANY`, `INST_RETIRED.ANY_P`, `TOPDOWN_BAD_SPECULATION.ALL`, `TOPDOWN_BE_BOUND.ALL`, `TOPDOWN_BE_BOUND.ALL_P`, `TOPDOWN_FE_BOUND.ALL`, and `TOPDOWN_RETIRING.ALL`. Counter declarations include generic counters `0,1,2,3,4,5,6,7`, fixed counters 0 through 2 for instructions and clocks, and topdown counters 36, 37, and 38.

## Control flow

The JSON is declarative. Perf's pmu-events generator parses these objects and emits model-specific aliases. Runtime alias lookup maps branch, clock, instruction, and topdown names to either programmable event selectors or fixed/topdown counter numbers. Alias pairs such as `CPU_CLK_UNHALTED.CORE_P`/`THREAD_P` and `TOPDOWN_BE_BOUND.ALL`/`ALL_P` share encodings or descriptions to preserve expected naming compatibility.

## Dependencies

This file depends on perf's core PMU event schema, Clearwater Forest model selection, fixed counter support, and topdown counter support. Event encodings depend on hardware definitions for branch retirement, misprediction retirement, clock cycles, reference cycles, retired instructions, and topdown slot accounting.

## Integration points

The events become user-facing selectors for `perf stat`, `perf record`, and `perf list`. Fixed-counter aliases integrate with perf's special handling for architectural fixed counters, while the topdown aliases integrate with perf's topdown analysis path and slot-based reporting. Other Clearwater Forest event files provide supporting cache, memory, frontend, and virtual-memory details for explaining pipeline symptoms.

## Risks

Clock and instruction aliases include both fixed-counter and programmable-counter forms, so users and metrics may choose counters with different scheduling behavior. Topdown counters require correct counter numbering and PMU support; wrong counter IDs would break high-level pipeline analysis. Alias compatibility entries can be confusing if two names map to the same event. Grouping many pipeline, fixed, and programmable events may exceed available counters or introduce multiplexing.

## Test/build signals

The file should parse as a 15-object JSON array with the expected branch, clock, instruction, and topdown families. Perf build validation should accept fixed counter declarations and topdown counter IDs. Runtime smoke testing on Clearwater Forest hardware should verify common selectors such as `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.THREAD`, `BR_MISP_RETIRED.ALL_BRANCHES`, and `TOPDOWN_RETIRING.ALL` appear in `perf list` and can be opened by `perf stat`.
