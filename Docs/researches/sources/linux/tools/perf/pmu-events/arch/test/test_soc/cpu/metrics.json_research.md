# Research: sources/linux/tools/perf/pmu-events/arch/test/test_soc/cpu/metrics.json

## Purpose
This file defines synthetic CPU metrics for perf's test SoC. It is primarily a fixture for metric-expression parsing, metric grouping, dependency resolution, escaped event names, helper functions, and recursion behavior.

## Important APIs/Data Structures
The file contains 15 metric objects using `MetricExpr`, `MetricName`, and sometimes `MetricGroup`. Metrics include `CPI`, `IPC`, `Frontend_Bound_SMT`, cache miss metrics, L2 hit/miss ratios, recursive-style test metrics `M1`, `M2`, `M3`, and `L1D_Cache_Fill_BW`. Expressions cover division, nested parentheses, escaped hyphenated event names, `max(...)`, `d_ratio(...)`, metric references, and `duration_time`.

## Control Flow
Perf's metric engine parses and evaluates these expressions after resolving raw event aliases and referenced metrics. Some metrics depend on previous metric names, such as `CPI` using `IPC` and `cache_miss_cycles` using `dcache_miss_cpi` plus `icache_miss_cycles`. The `M1` and `M2` pair intentionally exercises recursive dependency handling, while `M3` is self-referential through `1/M3`.

## Dependencies
The expressions depend on synthetic event names such as `inst_retired.any`, `cpu_clk_unhalted.thread`, `cpu_clk_unhalted.one_thread_active`, `cpu_clk_unhalted.ref_xclk`, `idq_uops_not_delivered.core`, `l1d-loads-misses`, `l1i-loads-misses`, `l2_rqsts.*`, `l1d.replacement`, and `duration_time`. They also depend on perf metric helper functions and group handling.

## Integration Points
This file integrates with perf tests for CPU metric parsing and generated metric tables. `MetricGroup=group1` on `IPC` and `cache_miss_cycles` checks grouping behavior. Escaped hyphenated events test parser treatment of event names that would otherwise look like subtraction.

## Risks
Because this is test data, simplification can reduce coverage. The recursive metrics are likely intentional edge cases and should not be treated as normal production formulas. Escaping in `l1d\\-loads\\-misses` and `l1i\\-loads\\-misses` is easy to break when editing JSON strings.

## Test/Build Signals
Expected signals include JSON parsing, metric parser acceptance, correct preservation of escaped event names, detection or handling of recursive metric references, and generated-table tests that retain metric groups. Runtime numeric correctness is secondary to parser and dependency behavior for this fixture.
