# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/adln-metrics.json

## Purpose
Defines 94 Alder Lake-N derived metrics. The file combines power-state residency, SMI accounting, summary ratios, and Topdown/TMA level 1 through level 3 formulas for frontend, backend, bad speculation, machine clear, resource-bound, memory-execution, and load/store-bound analysis.

## Important APIs/data structures
The top-level structure is a JSON array with 94 entries. 94 entries define derived metrics with `MetricName` and `MetricExpr`; representative names include `C10_Pkg_Residency`, `C1_Core_Residency`, `C2_Pkg_Residency`, `C3_Pkg_Residency`, `C6_Core_Residency`, `C6_Pkg_Residency`, `C7_Core_Residency`, `C8_Pkg_Residency`. Metric grouping tokens present here include `Default`, `Ifetch`, `Load_Store_Miss`, `Mem_Exec`, `Power`, `Summary`, `TopdownL1`, `TopdownL2`, `TopdownL3`, `load_store_bound`, and others. Observed fields are `BriefDescription`, `DefaultMetricgroupName`, `MetricExpr`, `MetricGroup`, `MetricName`, `MetricThreshold`, `MetricgroupNoGroup`, `PublicDescription`, `ScaleUnit`.

## Control flow
No code executes here; perf's metric parser evaluates MetricExpr strings after resolving event aliases, MSR counters, cstate pseudo-events, constants, and helper functions. MetricGroup strings drive grouping in perf list and perf stat metric selection.

## Dependencies
Depends on event names from the Alder Lake-N event JSON files plus pseudo-events such as msr@tsc@, msr@aperf@, msr@smi@, and cstate residency events. Topdown metrics depend on TOPDOWN_* events and CPU_CLK_UNHALTED.CORE normalization by five issue slots.

## Integration points
This is the main higher-level analysis surface for Alder Lake-N in perf. It connects raw PMU events to user-facing metric groups such as Power, Summary, TopdownL1, TopdownL2, TopdownL3, Ifetch, Mem_Exec, and load_store_bound.

## Risks
MetricExpr syntax is dense and sensitive to alias spelling, escaping, and divide-by-zero behavior. Some formulas compose other metrics, so a broken base metric can cascade through multiple Topdown groups.

## Test/build signals
Build-time signals are successful JSON parsing and metric expression compilation. Runtime signals are perf stat -M for representative Power, Summary, and Topdown groups on Alder Lake-N hardware, including checks that SMI expressions handle zero SMI counts.
