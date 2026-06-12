# Research: sources/linux/tools/perf/pmu-events/arch/arm64/freescale/imx95/sys/metrics.json

## Purpose
This source file is a perf PMU event-table fragment for the Freescale/NXP imx95 system DDR PMU. It documents derived perf metrics built from event expressions and contributes 110 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `imx95_bandwidth_usage.lpddr5`, `imx95_bandwidth_usage.lpddr4x`, `imx95_ddr_read.all`, `imx95_ddr_write.all`, `imx95_ddr_read.a55_all`, `imx95_ddr_write.a55_all_1`, `imx95_ddr_write.a55_all_2`, `imx95_ddr_read.a55_0`, `imx95_ddr_write.a55_0`, `imx95_ddr_read.a55_1`, `imx95_ddr_write.a55_1`, `imx95_ddr_read.a55_2`, `imx95_ddr_write.a55_2`, `imx95_ddr_read.a55_3`, and 96 more.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `BriefDescription`, `Compat`, `MetricExpr`, `MetricName`, `ScaleUnit`, `Unit`.
- Metric records use `MetricName`, `MetricExpr`, and `ScaleUnit`; representative metrics include `imx95_bandwidth_usage.lpddr5`, `imx95_bandwidth_usage.lpddr4x`, `imx95_ddr_read.all`, `imx95_ddr_write.all`, `imx95_ddr_read.a55_all`, `imx95_ddr_write.a55_all_1`, `imx95_ddr_write.a55_all_2`, `imx95_ddr_read.a55_0`, `imx95_ddr_write.a55_0`, `imx95_ddr_read.a55_1`, `imx95_ddr_write.a55_1`, `imx95_ddr_read.a55_2`, `imx95_ddr_write.a55_2`, `imx95_ddr_read.a55_3`, and 96 more.
- System PMU binding is expressed through `Unit`, with value(s) `imx9_ddr`.
- Platform matching is expressed through `Compat`, with value(s) `imx95`.
- Metric presentation uses `ScaleUnit`, including `1e2%`, `9.765625e-4KB`.

## Control Flow
There is no executable control flow in this JSON file. The effective flow is data driven: perf tooling parses the array, validates object fields, resolves any architectural aliases, and emits event or metric records into the generated PMU lookup tables.
For metric entries, runtime control continues when `perf stat -M` evaluates `MetricExpr` against collected counters, applies the scale unit, and prints the derived value.

## Dependencies
- perf pmu-events JSON ingestion expects the top-level array of event/metric objects.
- Metrics depend on all events named in `MetricExpr` being available under the same PMU/compatibility context.
- `Compat` filters restrict visibility to matching CPU, SoC, or board identifiers.

## Integration Points
Perf consumes this file as a system PMU event table under the Arm64 Freescale/NXP hierarchy. The `imx*_ddr.*` raw events and `imx*_ddr_*` metrics become `perf list` names for DDR controller analysis on matching i.MX platforms.

## Risks
- Metric expressions reference event names textually, so renaming an input event or changing scale units can invalidate derived results.
- `Compat` gating is board/SoC-specific; a mismatch hides events from the intended platform or exposes them on unsupported systems.
- `Unit` must match the sysfs PMU name used by perf, otherwise valid metrics cannot bind to counters at runtime.
- DDR bandwidth metrics assume the documented counter width and transfer granularity; board memory type differences affect interpretation.
- Ratios can divide by zero on idle or unsupported workloads unless perf metric handling preserves its usual guarded evaluation behavior.

## Test/Build Signals
- JSON parse success is the first signal; this file loaded as a top-level array during this research pass.
- A perf pmu-events build should regenerate the event database without schema errors, unknown architectural aliases, duplicate names, or unresolved metric inputs.
- Metric smoke testing should include `perf stat -M` for representative metrics and should check that expressions produce sane units on a matching platform.
