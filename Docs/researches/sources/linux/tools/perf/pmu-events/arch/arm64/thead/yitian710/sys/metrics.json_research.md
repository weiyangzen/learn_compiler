# Research: sources/linux/tools/perf/pmu-events/arch/arm64/thead/yitian710/sys/metrics.json

## Purpose
This file defines 2 Yitian710 `ali_drw` sys PMU metrics: aggregate DDR read bandwidth and aggregate DDR write bandwidth. The metrics convert raw DFI data cycle events into bandwidth values.

## Important APIs/data structures
The JSON array uses metric objects with `MetricName`, `MetricExpr`, `MetricGroup`, `ScaleUnit`, `BriefDescription`, `Unit`, and `Compat`. The metric names are `ddr_read_bandwidth.all` and `ddr_write_bandwidth.all`; both are scoped to the `ali_drw` unit and use raw events from `ali_drw.json`, especially DFI read/write cycle counters.

## Control flow
Perf's metric generator parses these records and records their expressions under the `ali_drw` sys PMU. At runtime, perf expands a requested bandwidth metric into the referenced DRAM-controller events, collects the raw counts, evaluates the expression, and prints the result using the declared scale unit.

## Dependencies
The file depends on raw event names from `ali_drw.json`, the Yitian710 `ali_drw` PMU driver, and perf's metric expression evaluator. The formulas also depend on assumptions about DFI bus width, cycle accounting, and conversion to bandwidth units.

## Integration points
The metrics are the higher-level consumer of the raw Yitian710 DRAM event table. They integrate with `perf stat -M` and memory-performance dashboards that prefer read/write bandwidth over lower-level controller command counts.

## Risks
If any referenced raw event is renamed or removed, metric generation or runtime expansion can fail. Incorrect scale units or bus-width assumptions would produce plausible but wrong bandwidth values, so formula changes require hardware validation.

## Test/build signals
Signals include valid JSON, successful metric expression parsing, and no unresolved `ali_drw` event references. Runtime signals include `perf stat -M ddr_read_bandwidth.all,ddr_write_bandwidth.all` producing nonzero values under streaming read/write workloads on Yitian710 hardware.
