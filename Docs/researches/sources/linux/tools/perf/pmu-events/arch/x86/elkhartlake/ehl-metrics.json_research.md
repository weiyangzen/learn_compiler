# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/ehl-metrics.json

## Purpose

This JSON file defines derived metrics for Elkhart Lake systems. Instead of raw PMU events, it provides named formulas for common performance ratios and rates such as IPC, CPI, branch density, L3 cache fill bandwidth, CPU utilization, average frequency, turbo utilization, and kernel utilization.

The file contains 11 metric records consumed by perf's metric expression infrastructure.

## Important APIs/Data Structures

The top-level structure is a JSON array of metric objects. Each object uses `MetricName`, `MetricExpr`, and `BriefDescription`. `MetricExpr` strings reference raw events or other metrics, for example `INST_RETIRED.ANY / cycles`, `1 / IPC`, `64 * LONGEST_LAT_CACHE.MISS / 1000000000`, and `CPU_CLK_UNHALTED.REF_TSC / msr@tsc@`.

Important referenced symbols include `INST_RETIRED.ANY`, `cycles`, `BR_MISP_RETIRED.ALL_BRANCHES`, `BR_INST_RETIRED.ALL_BRANCHES`, `LONGEST_LAT_CACHE.MISS`, `CPU_CLK_UNHALTED.REF_TSC`, `cycles:k`, and `msr@tsc@`.

## Control Flow

Perf parses the metric definitions at build time into generated metric tables. At runtime, when a user requests a metric group or metric name, perf expands `MetricExpr` into the necessary event reads, evaluates dependencies such as `CPI` depending on `IPC`, and prints the derived value.

The file has expression dependencies but no procedural control flow. A metric such as `CPI` relies on the `IPC` metric name being resolvable by the metric evaluator.

## Dependencies

The file depends on raw event definitions from sibling Elkhart Lake files, especially `pipeline.json` for instructions, cycles, branch retired events, and reference-clock events, plus `cache.json` for `LONGEST_LAT_CACHE.MISS`. It also depends on perf's metric expression language, including arithmetic operators, event modifiers such as `:k`, and the `msr@tsc@` pseudo event.

Because the expressions reference generic aliases such as `cycles`, perf must provide the expected alias mapping for the selected PMU.

## Integration Points

These metrics integrate with `perf stat -M` and with any generated metric groups that include Elkhart Lake formulas. They bridge raw event tables and user-facing performance diagnosis by turning counts into rates or ratios.

The formulas also integrate with event scheduling: requesting a metric may require perf to program several raw events at once, so counter capacity from `counter.json` and event constraints from raw event files influence whether a metric can be measured without multiplexing.

## Risks

Division by zero is a runtime risk for metrics such as `IPC`, `CPI`, `IpMispredict`, and `IpBranch` when denominators are zero or unavailable. Another risk is stale event naming: if any referenced raw event is renamed or removed, the metric becomes unresolved.

Frequency and utilization formulas depend on correct `msr@tsc@` handling and reference-clock semantics. The L3 fill bandwidth formula assumes 64-byte cache lines and scales by one billion, so users must interpret it in the context of the measurement interval and perf's metric normalization.

## Test/Build Signals

Build signals include successful metric parser validation and no unresolved event references during perf's pmu-events generation. Runtime smoke tests include `perf stat -M IPC,CPI,CPU_Utilization` and `perf stat -M L3_Cache_Fill_BW` on Elkhart Lake hardware.

For source-only validation, the file parses as an 11-record JSON array and every record has `MetricName`, `MetricExpr`, and `BriefDescription`.
