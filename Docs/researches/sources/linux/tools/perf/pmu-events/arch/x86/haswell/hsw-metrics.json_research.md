# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/hsw-metrics.json

## Purpose

`hsw-metrics.json` defines derived perf metrics for Intel Haswell client systems. The file turns raw PMU, uncore, MSR, and tool events into higher-level measurements such as package and core C-state residency, uncore frequency, SMI time, and Top-Down Microarchitecture Analysis categories.

## Important APIs/Data Structures

The file is a JSON array of metric descriptor objects. The key fields are `MetricName`, `MetricExpr`, `MetricGroup`, `BriefDescription`, `PublicDescription`, `ScaleUnit`, `MetricThreshold`, `MetricConstraint`, and `MetricgroupNoGroup`. `MetricExpr` is the main contract: it names source events and combines them with arithmetic, ratios, helper variables, and perf metric syntax. Representative metrics include `C2_Pkg_Residency`, `UNCORE_FREQ`, `smi_cycles`, `tma_backend_bound`, `tma_frontend_bound`, `tma_memory_bound`, and deeper `tma_*` category metrics.

## Control Flow

There is no executable control flow in the JSON file. Perf's metric tooling parses the array, resolves each `MetricExpr` against events available for Haswell, groups metrics using `MetricGroup`, and exposes them through `perf list`, `perf stat -M`, and generated PMU event tables. Evaluation happens when a user selects a metric: perf schedules the referenced events, collects counts, and computes the expression.

## Dependencies

These metrics depend on Haswell event names defined in sibling PMU JSON files, model-specific events such as `msr@tsc@`, C-state events such as `cstate_pkg@...@` and `cstate_core@...@`, and perf's metric expression parser. The top-down metrics also depend on consistent slot, cycle, instruction, branch, cache, TLB, offcore, and uncore event semantics.

## Integration Points

The file integrates raw Haswell event catalogs with user-facing derived metrics. `MetricGroup` values connect the metrics to group descriptions in `metricgroups.json`, and many `tma_*` names form a hierarchy of Top-Down categories used for bottleneck analysis. The `ScaleUnit` and threshold fields feed display formatting and warning classification in perf metric output.

## Risks

The biggest risk is expression drift: a renamed event, changed helper, or invalid arithmetic expression can make a metric unavailable or misleading. Top-down formulas are sensitive to ratios and shared subexpressions, so small denominator or slot-model mistakes can produce plausible but wrong percentages. Metrics that reference MSR, uncore, or package-wide events may fail or schedule differently depending on permissions and hardware support.

## Test/Build Signals

Useful signals include successful JSON parsing, successful perf PMU table generation, `perf list` showing Haswell metrics and groups, and `perf stat -M` accepting representative Power, Summary, and `tma_*` metrics. Runtime validation should check that percentage metrics use expected `ScaleUnit` formatting and that event scheduling succeeds on Haswell hardware for both core and uncore-backed metrics.
