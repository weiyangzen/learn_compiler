# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/jkt-metrics.json

## Purpose

This file defines derived JakeTown perf metrics. Unlike raw event files, it supplies formulas, metric names, grouping tags, thresholds, constraints, and scale units for power residency, SMI visibility, uncore frequency, topdown analysis, frontend/backend breakdowns, memory behavior, FP arithmetic, pipeline summary, and OS/system indicators.

## Important APIs/data structures

The file is a JSON array of 72 metric descriptor objects. Important fields are `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, optional `PublicDescription`, `MetricThreshold`, `MetricConstraint`, `MetricgroupNoGroup`, and `ScaleUnit`.

Major metric families include package/core C-state residency metrics, `UNCORE_FREQ`, `smi_cycles`, `smi_num`, and many `tma_*` metrics. The topdown metrics include level-1 categories such as `tma_frontend_bound`, `tma_bad_speculation`, `tma_backend_bound`, and `tma_retiring`, then refine them into branch mispredicts, machine clears, fetch latency/bandwidth, core bound, memory bound, DRAM/L3/store bound, FP scalar/vector, microcode sequencer, and ports utilization.

`MetricExpr` is the central data structure: it references raw events, other metrics, constants, conditional expressions, model variables such as `#SMT_on` and `#num_dies`, and perf event syntax fragments such as `cpu@...@`, `msr@...@`, and cstate aliases.

## Control flow

The file has declarative expression flow rather than executable code. Perf's metric parser resolves each `MetricExpr`, expands referenced metrics and events, applies constraints such as `NO_GROUP_EVENTS` or `NO_GROUP_EVENTS_SMT`, and evaluates the expression after collecting the needed counters.

Several formulas are layered. For example, `tma_backend_bound` depends on `tma_frontend_bound`, `tma_bad_speculation`, and `tma_retiring`; `tma_memory_bound` contributes to `tma_dram_bound`, `tma_l3_bound`, `tma_mem_bandwidth`, and `tma_mem_latency`; and FP vector submetrics roll up into `tma_fp_vector` and `tma_fp_arith`.

## Dependencies

The metrics depend on raw events from JakeTown event files, including frontend events such as `IDQ_UOPS_NOT_DELIVERED.CORE`, floating-point events such as `FP_COMP_OPS_EXE.SSE_*` and `SIMD_FP_256.*`, cache/offcore events such as `MEM_LOAD_UOPS_RETIRED.*` and `OFFCORE_REQUESTS_OUTSTANDING.*`, and events from other JakeTown categories not included in this work item.

They also depend on perf's metric expression language, MSR and cstate pseudo-events, duration/time variables, SMT and die-count variables, threshold evaluation, and grouping semantics. `ScaleUnit: "100%"` marks ratio metrics intended to display as percentages.

## Integration points

The file integrates with `perf stat -M`, metric group listing, topdown analysis output, and threshold-based metric highlighting. It ties together raw event JSON files across JakeTown into user-facing metrics such as Power, SoC, Summary, Pipeline, TopdownL1 through TopdownL5, MemoryBound, FetchLat, FetchBW, Compute, Flops, Retire, OS, and SMI groups.

This file is a major integration point for the other source files in this work item: it references virtual-memory style DTLB/ITLB events, frontend delivery events, cache/offcore events, and floating-point execution events to compute higher-level bottleneck descriptions.

## Risks

Metric expressions are sensitive to missing raw events, renamed events, unsupported MSR/cstate aliases, and grouping limits. Constraints such as `NO_GROUP_EVENTS` and `NO_GROUP_EVENTS_SMT` indicate formulas that may be invalid or difficult to collect as a single event group.

Several formulas use divisions that assume nonzero denominators, although some include conditionals. Topdown sibling metrics can overlap, and descriptions sometimes state that values may exceed a parent or overlap with siblings. Thresholds are diagnostic heuristics, not correctness checks, and should not be treated as universal performance rules.

## Test/build signals

Validation should confirm that the JSON parses to 72 metric descriptors and that every descriptor has `MetricName`, `MetricExpr`, `MetricGroup`, and `BriefDescription`. Perf metric validation should resolve referenced events and metrics, parse conditionals and escaped event syntax, and preserve constraints and scale units.

Runtime signals include `perf list metric` or equivalent metric listing showing JakeTown metric groups, and representative `perf stat -M` invocations either collecting metrics successfully or reporting clear unsupported-event/grouping diagnostics when hardware, kernel PMU support, or permissions are missing.
