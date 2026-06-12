# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/pipeline.json

## Purpose

This JSON file defines Elkhart Lake pipeline, retirement, branch, clock, load-blocking, machine-clear, topdown, and uop events for perf. It supplies core pipeline events used directly by users and indirectly by metrics such as IPC, CPI, branch density, CPU utilization, and frequency.

The file contains 60 event records.

## Important APIs/Data Structures

The file is a JSON array of event objects with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, `PublicDescription`, `PEBS`, and `Deprecated`. It includes fixed-counter records for `INST_RETIRED.ANY`, `CPU_CLK_UNHALTED.CORE`, and `CPU_CLK_UNHALTED.REF_TSC`, alongside programmable aliases such as `INST_RETIRED.ANY_P`.

Major families include `BR_INST_RETIRED.*`, `BR_MISP_RETIRED.*`, `BTCLEAR.ANY`, `CPU_CLK_UNHALTED.*`, `CYCLES_DIV_BUSY.*`, `INST_RETIRED.*`, `LD_BLOCKS.*`, `MACHINE_CLEARS.*`, `TOPDOWN_*`, `UOPS_ISSUED.ANY`, and `UOPS_RETIRED.*`.

## Control Flow

Build-time perf tooling turns each event object into generated PMU event tables. Runtime control is event lookup and programming: fixed-counter records select fixed PMU counters, while programmable records use the generic counter constraints in `Counter`.

The topdown records provide slots or category counts that perf can combine into topdown-style analyses. There is no procedural flow inside the JSON, but fixed and programmable counter records follow different runtime programming paths in the x86 PMU backend.

## Dependencies

This file depends on Elkhart Lake PMU encodings for branch retirement, clock, uop, load-blocking, machine-clear, and topdown events. It depends on the perf parser's handling of fixed-counter labels such as `Fixed counter 0`, `Fixed counter 1`, and `Fixed counter 2`.

`ehl-metrics.json` depends heavily on this file for `INST_RETIRED.ANY`, branch retired and mispredicted events, `CPU_CLK_UNHALTED.REF_TSC`, `cycles`, and kernel-mode cycle expressions.

## Integration Points

The records integrate with `perf stat`, `perf record`, `perf list`, metric evaluation, and topdown analysis. Branch events support branch prediction diagnostics, clock events support utilization and frequency metrics, and load-blocking or machine-clear events help explain backend or bad-speculation categories.

Fixed counter definitions are particularly important because perf can often schedule them alongside generic counters with lower multiplexing pressure.

## Risks

Changing canonical event names in this file risks breaking derived metrics and existing user commands. Deprecated records such as `CYCLES_DIV_BUSY.ANY` need to remain clearly marked so users prefer more specific replacements.

Topdown events are sensitive to hardware generation semantics. Treating topdown categories as portable across CPU models without checking definitions can produce misleading comparisons. Fixed-counter records must retain correct counter assignments, or common events like retired instructions and cycles will be misprogrammed.

## Test/Build Signals

The file should parse as a 60-record JSON array. Build validation is successful pmu-events generation and no unresolved references from `ehl-metrics.json`. Runtime smoke tests include `perf stat -e INST_RETIRED.ANY,CPU_CLK_UNHALTED.CORE,BR_MISP_RETIRED.ALL_BRANCHES` and a metric test such as `perf stat -M IPC,CPI`.
