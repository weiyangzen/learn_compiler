# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/pipeline.json

## Purpose

`pipeline.json` defines Knights Landing core PMU events for retired branches, branch mispredictions, clocks, retired instructions, machine clears, allocation stalls, recycle queue conditions, reservation-station stalls, divider busy cycles, and retired micro-ops. It is the main pipeline-level event catalog for perf on this CPU family.

## Important APIs and Data Structures

- The file is a JSON array with 45 event records.
- Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`.
- PEBS/Data_LA markers appear on 21 events: all `BR_INST_RETIRED.*`, all `BR_MISP_RETIRED.*`, `INST_RETIRED.ANY_PS`, `RECYCLEQ.LD_BLOCK_ST_FORWARD`, and `RECYCLEQ.LD_SPLITS`.
- Branch families include `BR_INST_RETIRED.*` and `BR_MISP_RETIRED.*` with subtypes for calls, far branches, indirect calls, conditional branches, non-return indirect branches, relative calls, returns, and taken conditionals.
- Clock and instruction baseline events include `CPU_CLK_UNHALTED.REF`, `CPU_CLK_UNHALTED.REF_TSC`, `CPU_CLK_UNHALTED.THREAD`, `CPU_CLK_UNHALTED.THREAD_P`, `INST_RETIRED.ANY`, `INST_RETIRED.ANY_P`, and `INST_RETIRED.ANY_PS`.
- Stall and recovery families include `MACHINE_CLEARS.*`, `NO_ALLOC_CYCLES.*`, `RECYCLEQ.*`, `RS_FULL_STALL.*`, `CYCLES_DIV_BUSY.ALL`, and `UOPS_RETIRED.*`.

## Control Flow

This is a declarative PMU event map. Perf parses the event records, generates named event tables, and at runtime maps names to event select, umask, counter restriction, and optional precise-sampling attributes. The branch-retired and branch-mispredicted families share structure, enabling direct ratio-style analysis when measured under compatible scheduling. The baseline clock and instruction events provide denominators for cycles-per-instruction and pipeline utilization analyses.

## Dependencies

The file depends on Knights Landing core PMU encodings, PEBS support for the marked precise events, and the counter capacity in `counter.json`. Many events are constrained to counters `0,1`; fixed-counter-like events such as instruction retired and unhalted cycles still appear as named records and must be handled according to their encoded counter restrictions and perf's scheduling rules.

## Integration Points

These events are exposed through `perf list`, `perf stat`, and `perf record`. They integrate with `frontend.json` for branch and fetch diagnosis, with `cache.json` for load/blocking and memory-retirement context, and with `floating-point.json` for FP-assist and SIMD-uop context. Derived metrics can use the clock, instruction, branch, uop, and stall events as core pipeline operands.

## Risks

Precise branch and recycle-queue events rely on PEBS behavior and may not provide expected attribution if precise sampling support is unavailable. Branch clear events from `frontend.json` should not be confused with retired branch misprediction events here. `NO_ALLOC_CYCLES.*`, `RS_FULL_STALL.*`, and `RECYCLEQ.*` are stall-condition counters with overlapping diagnostic domains, so summing them as mutually exclusive categories may be wrong. Counter scarcity on Knights Landing increases the chance of multiplexing when users request broad pipeline groups.

## Test and Build Signals

`jq empty` validates the file as JSON. Build signals include generated PMU tables and `perf list` entries for branch, clock, instruction, and stall events. Runtime checks should include baseline `perf stat` runs for `CPU_CLK_UNHALTED.THREAD`, `INST_RETIRED.ANY`, `UOPS_RETIRED.ALL`, branch retired/mispredicted pairs, and one PEBS-capable branch or recycle-queue event sampled with `perf record` on Knights Landing hardware.
