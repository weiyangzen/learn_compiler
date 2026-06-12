# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/pipeline.json

## Purpose
Defines 87 Alder Lake-N pipeline events covering arithmetic divider activity, retired branches, branch mispredictions, dispatch and rename stalls, frontend/topdown slot events, machine clears, uop delivery, uop retirement, and slots.

## Important APIs/data structures
The top-level structure is a JSON array with 87 entries. 87 entries define raw PMU aliases with `EventName`; representative names include `ARITH.DIV_ACTIVE`, `ARITH.DIV_OCCUPANCY`, `ARITH.DIV_UOPS`, `ARITH.IDIV_ACTIVE`, `ARITH.IDIV_OCCUPANCY`, `ARITH.IDIV_UOPS`, `BR_INST_RETIRED.ALL_BRANCHES`, `BR_INST_RETIRED.CALL`. Observed fields are `BriefDescription`, `Counter`, `CounterMask`, `Deprecated`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
The file is declarative PMU metadata. Perf resolves each alias to an EventCode and UMask, then uses these counters directly or as base events for Topdown metrics in adln-metrics.json.

## Dependencies
Depends on broad core PMU support for ARITH, BR_INST_RETIRED, BR_MISP_RETIRED, CPU_CLK_UNHALTED, INT_MISC, MACHINE_CLEARS, TOPDOWN_*, UOPS_* and related encodings. Topdown formulas depend on these aliases being spelled consistently.

## Integration points
This is the raw event backbone for Alder Lake-N execution analysis. It feeds branch, bad speculation, backend/frontend, and retirement views in perf stat and Topdown metric groups.

## Risks
Several entries are marked deprecated in descriptions, and Topdown slot normalization is sensitive to the correct CPU clock and slot-width assumptions. Mixing cycle, slot, uop, and retired-instruction counters requires care.

## Test/build signals
Build-time validation should catch JSON and duplicate alias problems. Runtime tests should check perf list for TOPDOWN_* and UOPS_* aliases and run perf stat -M TopdownL1/TopdownL2 to verify metric dependencies resolve.
