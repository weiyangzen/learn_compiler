# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/skl-metrics.json

## Purpose

This JSON file defines derived Linux `perf` metrics for the client Skylake PMU event set. It is not a raw event table; it layers formulas over core PMU, uncore, cstate, MSR, and duration inputs so users can request higher-level ratios such as Top-Down Microarchitecture Analysis categories, cache and memory bottleneck estimates, branch quality, floating-point utilization, SMT utilization, SMI cost, TSX behavior, and package/core residency.

The file contains 222 metric records. Most records are named `tma_*`, which makes the file the main Skylake client Topdown metric definition source in this subset.

## Important APIs/Data Structures

The top-level structure is a JSON array of metric objects. Common fields are `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, `PublicDescription`, `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`.

`MetricExpr` is the important API surface. Expressions reference raw events such as `UOPS_RETIRED.RETIRE_SLOTS`, `IDQ_UOPS_NOT_DELIVERED.CORE`, `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEM_LOAD_RETIRED.L3_MISS`, `BR_MISP_RETIRED.ALL_BRANCHES`, cstate pseudo-events such as `cstate_pkg@c2\-residency@`, MSR pseudo-events such as `msr@tsc@`, and perf runtime variables such as `#SMT_on` and `#num_dies`. The expression language also uses conditional subexpressions, for example SMT-sensitive recovery-cycle formulas.

Representative metrics include package residency (`C2_Pkg_Residency`, `C3_Pkg_Residency`, `C6_Pkg_Residency`, `C7_Pkg_Residency`), SoC frequency (`UNCORE_FREQ`), level-one Topdown categories (`tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, `tma_retiring`), memory hierarchy metrics (`tma_dram_bound`, `tma_l3_bound`, `tma_dtlb_load`, `tma_store_stlb_miss`), and auxiliary diagnostic metrics (`smi_cycles`, `tsx_transactional_cycles`, `tma_info_*`).

## Control Flow

There is no procedural control flow in the file. The effective flow is declarative: perf's pmu-events generator parses the JSON, records metric names and expressions in generated tables, and runtime metric selection expands requested names or groups into event reads and expression evaluation.

Dependencies between metrics form the important execution order. For example, `tma_backend_bound` subtracts `tma_frontend_bound` and bad-speculation terms from the thread-slot budget, while many lower-level metrics gate their thresholds on parent metrics such as `tma_memory_bound` and `tma_backend_bound`. Perf must resolve these names, schedule the needed raw events, then evaluate formulas after counts are collected.

## Dependencies

This file depends on the sibling Skylake raw event files for referenced event names in frontend, pipeline, cache, memory, virtual-memory, and floating-point categories. It also depends on cstate and MSR pseudo PMUs for residency and TSC-based formulas, and on perf's metric expression parser for arithmetic, conditionals, grouping, thresholds, scale units, and constraints.

Several metrics depend on counter scheduling behavior rather than just name resolution. `MetricConstraint` values such as `NO_GROUP_EVENTS` indicate formulas that should avoid strict event grouping because the required raw events can exceed available counters or conflict with each other.

## Integration Points

The primary integration point is `perf stat -M`, where users request metric names or groups. `MetricGroup` strings integrate these formulas with `perf list` organization and with Topdown group expansion, including groups such as `TopdownL1`, `TopdownL2`, `MemoryBound`, `Frontend`, `Backend`, `Flops`, `Power`, and `SoC`.

The metrics also integrate with sampling guidance through descriptions that name sample events such as `MEM_LOAD_RETIRED.L3_MISS`, `FRONTEND_RETIRED.LATENCY_GE_4_PS`, and `UOPS_RETIRED.RETIRE_SLOTS`. Those descriptions tie high-level stat output back to lower-level events that can be used for follow-up `perf record` investigations.

## Risks

The largest risk is unresolved or semantically changed event names. A formula can parse as JSON but fail at runtime if a referenced raw event, pseudo-event, or helper metric is missing from the selected Skylake map. Another risk is denominator instability: many ratios divide by thread slots, clocks, branch counts, or duration, so idle workloads and very short measurements can produce zero-denominator or noisy results.

Topdown metrics are especially sensitive to SMT state, event multiplexing, and counter grouping. The conditional expressions using `#SMT_on` assume perf exposes the correct topology state. Metrics with parent-threshold logic can also be misleading if the parent metric was multiplexed or unavailable. Residency and frequency formulas depend on consistent `msr@tsc@`, cstate, die-count, and duration semantics.

## Test/Build Signals

Source-level validation signals are successful JSON parsing and a 222-record array with metric objects containing `MetricName` and `MetricExpr`. Build validation is successful perf pmu-events generation with no metric parser errors and no unresolved Skylake metric references.

Runtime smoke tests on matching Skylake hardware include `perf list metric`, `perf stat -M tma_frontend_bound,tma_backend_bound,tma_bad_speculation,tma_retiring`, and targeted checks such as `perf stat -M UNCORE_FREQ,C2_Pkg_Residency`. For formulas with constraints, a useful signal is that perf can either schedule the needed events or reports multiplexing/constraint limitations clearly rather than silently producing invalid ratios.
