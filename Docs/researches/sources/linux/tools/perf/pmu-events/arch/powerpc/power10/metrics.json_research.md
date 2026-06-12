# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/metrics.json

## Purpose

This file defines 168 derived performance metrics for the Power10 perf PMU event catalog. Unlike raw event lists, these records use `MetricName` and `MetricExpr` to expose higher-level ratios, rates, CPI components, memory locality indicators, instruction miss attribution, and translation miss breakdowns. The file gives perf users named formulas built from lower-level `PM_*` events.

## Important APIs/Data Structures

The top-level structure is a JSON array of metric objects. Every object has `BriefDescription`, `MetricExpr`, `MetricGroup`, and `MetricName`; 81 entries also include `ScaleUnit`, mostly `1%`. The major metric groups are `CPI`, `dL1_Reloads`, `General`, `Translation`, `Instruction_Misses`, `Others`, `Memory`, `Instruction_Stats`, and the combined `CPI;CPI_STALL_RATIO`.

The most important fields are:

- `MetricName`: stable perf-visible metric identifier, such as `RUN_CYCLES_RATE`, `CYCLES_PER_INSTRUCTION`, `IPC`, and `DERAT_MISS_RATE`.
- `MetricExpr`: arithmetic expression over event names or other metrics, such as `PM_CYC / PM_INST_CMPL`, `PM_RUN_INST_CMPL / PM_RUN_CYC`, and `DMISS_L3MISS_STALL_CPI / RUN_CPI * 100`.
- `MetricGroup`: grouping metadata that lets related metrics be displayed or selected together.
- `ScaleUnit`: result scaling and unit metadata; percentage-style metrics use `1%`.

## Control Flow

The JSON has no executable control flow. Its effective flow is declarative: perf's PMU-event ingestion reads each metric object, registers the `MetricName`, resolves all event and metric references inside `MetricExpr`, applies the optional scale/unit, and makes the metric selectable through perf metric reporting. Several expressions depend on base counters such as `PM_CYC`, `PM_INST_CMPL`, `PM_RUN_INST_CMPL`, `PM_RUN_CYC`, `PM_LD_DEMAND_MISS_L1`, and `PM_DERAT_MISS`.

There are layered formulas. For example, `DCACHE_MISS_CPI` uses `DMISS_L3MISS_STALL_CPI` and `RUN_CPI`, both defined in this same file, so the consumer must handle metric-to-metric dependencies as well as metric-to-event dependencies.

## Dependencies

The file depends on raw Power10 events named in the expressions. Key dependencies include run and completion counters from the Power10 PMC event set, pipeline stall counters from the Power10 pipeline event set, data reload source events, instruction source events, and translation events. The expressions also depend on consistent perf metric expression parsing for arithmetic operators, parentheses, and semicolon-separated metric groups.

This file does not define the raw `PM_*` events itself; it assumes those event names are supplied by sibling Power10 event JSON files in the perf PMU catalog.

## Integration Points

The file integrates with perf as the Power10 metric layer. It turns raw event aliases into user-facing metrics for CPI analysis, dispatch/issue/execution/completion stall analysis, branch and flush rates, data-cache reload source attribution, instruction-cache miss attribution, memory locality, and ERAT/DTLB miss analysis.

The `MetricGroup` values are integration points for commands or UIs that request grouped metrics. The repeated denominator `PM_RUN_INST_CMPL` makes many metrics suitable for per-completed-run-instruction analysis, while `PM_LD_DEMAND_MISS_L1` denominators support reload-source composition.

## Risks

The largest risk is denominator behavior. Many expressions divide by counters that can be zero for short runs or workloads that do not exercise a path, such as `PM_RUN_INST_CMPL`, `PM_LD_DEMAND_MISS_L1`, `PM_DERAT_MISS`, `PM_DATA_FROM_RMEM`, or `PM_L1_ICACHE_MISS`. Some nest-like defensive `1 + denominator` guards are not used here.

There is also a naming risk: misspelled metric names or raw event names will break formula resolution. One metric name is spelled `EXEC_STALL_UNKOWN_CPI`, so downstream references must match the existing spelling. Duplicate names such as `DISPATCH_STALL_FETCH_CPI` appear more than once and can create ambiguity if the loader expects uniqueness.

## Test/Build Signals

Useful signals are JSON validity, perf PMU-event table generation, and metric expression resolution on a Power10 event catalog. A focused validation should confirm that every object has required metric fields, all `MetricExpr` references resolve to raw events or previously/externally defined metrics, duplicate metric names are either accepted intentionally or reported, and percentage metrics have the intended `ScaleUnit`.
