# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power10/nest_metrics.json

## Purpose

This file defines 70 Power10 nest-level derived metrics for perf. The records focus on PowerBus, XLink, ALink, PCI, memory controller, and chip-level bandwidth or utilization measurements. These are not core PMU events; they are formulas over `hv_24x7@...@` event selectors with chip scoping.

## Important APIs/Data Structures

The file is a JSON array of metric objects. Every record has `MetricName`, `MetricExpr`, `ScaleUnit`, and `AggregationMode`; two records also include `MetricGroup` with `Memory_BW`.

Important fields:

- `MetricName`: user-facing metric name, such as `VEC_GROUP_PUMP_RETRY_RATIO_P01`, `TOTAL_INT_PB_BW`, `XLINK0_OUT_TOTAL_UTILIZATION`, `TOTAL_MCS_READ_BW_MC0_CHAN01`, and `PowerBUS_Frequency`.
- `MetricExpr`: formula over hypervisor 24x7 events, using selectors like `hv_24x7@PM_PB_RTY_VG_PUMP01\,chip\=?@`.
- `ScaleUnit`: encodes percentages, bandwidth units, raw scaling factors, or frequency scaling such as `1%`, `4`, `1.063%`, `5.24e-1MB`, `2.6e-1MB`, and `2.56e-7GHz`.
- `AggregationMode`: always `PerChip`, making chip-level aggregation part of the metric contract.
- `MetricGroup`: only present for chip memory read/write bandwidth summary metrics.

## Control Flow

The file is declarative. Perf reads each object, registers the metric, passes the `hv_24x7` event selectors to the appropriate PMU backend, aggregates per chip, and scales the resulting expression by `ScaleUnit`. Metric families are repetitive: pump metrics come in P01/P23 pairs, link utilization metrics enumerate links 0 through 7, and memory controller bandwidth metrics enumerate MC0 through MC3 channel 01.

Some retry-ratio formulas guard against a zero denominator by dividing by `1 + event`, while others divide directly by the pump count. Consumers therefore need normal metric expression handling rather than special JSON-specific branching.

## Dependencies

The formulas depend on the `hv_24x7` PMU event namespace and chip filter syntax. Referenced counters include PowerBus pump and retry events, PAU cycle events, XLink/ALink odd and even data or utilization events, PCI 32-byte transfer events, and MCS read/write data block counters.

The metrics also depend on per-chip aggregation semantics. If the `chip=?` binding is not understood or the 24x7 PMU is unavailable, these metrics cannot produce meaningful values.

## Integration Points

This file integrates the Power10 nest telemetry into perf's metric framework. It bridges hypervisor 24x7 counters to named metrics for system fabric analysis: pump retries, total pumps per PAU cycle, link utilization, link data utilization, PCI bandwidth, memory controller bandwidth, whole-chip memory bandwidth, and PowerBus frequency.

The two `Memory_BW` metrics are likely surfaced together by metric-group selection. The uniform `PerChip` aggregation makes these metrics suitable for per-chip dashboards or reports rather than per-thread or per-core views.

## Risks

The main risks are expression syntax and availability. The escaped commas in `hv_24x7@...\,chip\=?@` must remain valid for the perf parser. Any accidental unescaping, missing question mark, or renamed event selector would prevent the metric from resolving.

Several direct ratios divide by pump or cycle counters that can be zero on inactive hardware links. Scale factors encode hardware-specific unit conversions, so they are sensitive to event semantics. Link families are manually enumerated, which raises copy/paste risk across XLink and ALink indexes.

## Test/Build Signals

Validation should include JSON parsing, metric expression parsing with escaped event selectors, and successful resolution of every `hv_24x7` event name. Runtime smoke testing should confirm that per-chip aggregation works, inactive chips or links do not crash metric evaluation, and the `Memory_BW` group displays both read and write chip bandwidth metrics.
