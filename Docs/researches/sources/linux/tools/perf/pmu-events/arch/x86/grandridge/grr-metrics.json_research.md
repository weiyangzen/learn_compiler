# Research: sources/linux/tools/perf/pmu-events/arch/x86/grandridge/grr-metrics.json

## Purpose
This JSON array defines 124 Grand Ridge derived metrics. It includes power residency, CPI and frequency, memory and I/O bandwidth, load/store miss rates, SMI metrics, arithmetic mix, system utilization, and a multi-level top-down microarchitecture analysis hierarchy.

## Important APIs/Data Structures
Metric records use `MetricName`, `MetricExpr`, `BriefDescription`, `MetricGroup`, and `ScaleUnit`, with optional `PublicDescription`, `MetricThreshold`, and `MetricgroupNoGroup`. Groups include `Power`, `Summary`, `Flops`, `Ifetch`, `Load_Store_Miss`, `Mem_Exec`, `TopdownL1`, `TopdownL2`, `TopdownL3`, and semicolon-separated `tma_*` group paths.

## Control Flow
The file is a formula graph. Consumers evaluate `MetricExpr` values from PMU events, MSR values, constants, and other metric names. Top-down metrics use dependencies such as `tma_frontend_bound`, `tma_backend_bound`, `tma_bad_speculation`, and `tma_retiring`; thresholds then classify when a metric is noteworthy.

## Dependencies
Metric expressions depend on event names from the Grand Ridge event files, MSR-style inputs such as `msr@tsc@`, c-state residency inputs, and other metrics in the same file. Scale units include percentages, GHz, MB/s, SMI counts, per-instruction rates, and per-second rates.

## Integration Points
This is the high-level Grand Ridge analysis layer. It integrates with `metricgroups.json` for group descriptions and with cache, memory, frontend, floating-point, pipeline, and other event files for raw event inputs.

## Risks
Metric expressions are sensitive to event-name spelling, escaped characters, and formula dependency order. Semicolon-separated `MetricGroup` values represent multiple group memberships, not literal single groups. `MetricThreshold` expressions are advisory classification logic and should not be confused with event programming thresholds.

## Test/Build Signals
The file parsed as a JSON array with 124 records. It contains 28 thresholded metrics, 10 records with `MetricgroupNoGroup`, and scale units `100%`, `1GHz`, `1MB/s`, `1SMI#`, `1per_instr`, and `1per_sec`.
