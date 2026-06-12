# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/bdw-metrics.json

## Purpose

This JSON file defines 146 Broadwell-specific perf metric records. Unlike raw event files, it gives derived formulas that perf can expose through metric names such as `tma_backend_bound`, `tma_frontend_bound`, `tma_memory_bound`, `tma_fp_arith`, C-state residency metrics, SMI metrics, and system summary metrics. The file is the Broadwell metric layer for top-down microarchitecture analysis and related power, memory, floating-point, branch, and pipeline summaries.

## Important APIs/Data Structures

Each entry is a JSON object in a top-level array. The important record fields are `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, optional `PublicDescription`, optional `MetricThreshold`, optional `MetricConstraint`, optional `MetricgroupNoGroup`, and optional `ScaleUnit`. These fields are data consumed by perf's PMU event generation and metric parser rather than C APIs.

The central data structure is the metric expression graph. `MetricExpr` strings reference raw PMU events, MSR pseudo-events, tool variables, constants, and other metrics. Examples include `tma_backend_bound = 1 - (tma_frontend_bound + tma_bad_speculation + tma_retiring)`, `tma_frontend_bound = IDQ_UOPS_NOT_DELIVERED.CORE / tma_info_thread_slots`, and `tma_fp_arith = tma_x87_use + tma_fp_scalar + tma_fp_vector`.

## Control Flow

At build or install time, perf tooling reads this JSON as declarative input and converts it into PMU event tables. At runtime, a user selecting a metric by name causes perf to parse the selected `MetricExpr`, resolve referenced metrics recursively, schedule the underlying events, collect counts, and evaluate the expression.

The file itself has no procedural control flow, but many expressions encode conditional flow through metric language constructs. Examples include SMT-sensitive terms using `if #SMT_on else`, guards such as `if msr@smi@ > 0 else 0`, and grouping constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT` that influence how perf may schedule component events.

## Dependencies

The metrics depend on Broadwell raw events that are defined across the neighboring PMU event JSON files, including frontend events such as `IDQ_UOPS_NOT_DELIVERED.CORE`, cache and memory events such as `MEM_LOAD_UOPS_RETIRED.L3_MISS`, floating-point events such as `FP_ARITH_INST_RETIRED.VECTOR`, and backend events not present in the five-file subset such as `UOPS_RETIRED.RETIRE_SLOTS`, `UOPS_ISSUED.ANY`, `CYCLE_ACTIVITY.*`, and `RESOURCE_STALLS.*`.

The file also depends on perf metric parser support for event names, metric references, escaped event names like `cstate_pkg@c2\\-residency@`, MSR pseudo-events such as `msr@tsc@`, variables such as `duration_time`, `#num_dies`, `#num_cpus`, and `#SMT_on`, arithmetic functions such as `max`, and scale units such as `100%`.

## Integration Points

This file integrates with perf stat and metric display paths through `MetricName` and `MetricGroup`. Groups such as `TopdownL1`, `TopdownL2`, `TopdownL3`, `TopdownL4`, `Power`, `MemoryBound`, `FetchBW`, `FetchLat`, `Flops`, and `Summary` let users request families of metrics instead of individual formulas.

It also integrates with raw event definition files in the same Broadwell architecture directory. For example, `tma_fp_scalar` and `tma_fp_vector` rely on events from `floating-point.json`, `tma_fetch_latency` and `tma_frontend_bound` rely on events from `frontend.json`, and memory-bound formulas rely heavily on cache/offcore events from `cache.json`. The top-down hierarchy is encoded through metric-to-metric references and group tags rather than through separate source code.

## Risks

Expression correctness is fragile because a typo in an event name, metric name, variable, or escaped pseudo-event can break evaluation only when that metric is requested. Recursive formulas also create hidden dependency risk: changing a base metric such as `tma_info_thread_slots` or `tma_frontend_bound` affects many derived metrics.

Several metrics divide by event sums or counts, so zero or near-zero denominators can produce invalid or misleading results if not guarded by the metric parser or by expression design. Constraints such as `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` are important because forcing incompatible events into a group can create scheduling failures or inaccurate multiplexed results.

Top-down metrics are architecture-specific. Reusing this file for a non-Broadwell model, or combining it with event definitions from a different CPU generation, risks plausible-looking but semantically wrong output.

## Test/Build Signals

The first validation signal is JSON parseability: the file is a valid top-level array with 146 objects. A stronger build signal is successful perf PMU event table generation for the Broadwell map, because that exercises required metric keys and parser syntax.

Runtime validation should include `perf list metric` or equivalent listing for Broadwell metrics, plus targeted `perf stat -M` checks for representative groups: top-down (`tma_backend_bound`, `tma_frontend_bound`), frontend (`tma_fetch_latency`), memory (`tma_memory_bound`), FP (`tma_fp_arith`), and power/SMI (`C6_Core_Residency`, `smi_num`). Useful failure signals include unresolved event names, metric parser errors, division/evaluation errors, and event scheduling errors caused by grouping constraints.
