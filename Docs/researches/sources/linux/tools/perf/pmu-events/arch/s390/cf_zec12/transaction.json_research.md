# Research: sources/linux/tools/perf/pmu-events/arch/s390/cf_zec12/transaction.json

## Purpose
This file defines one derived perf metric for zEC12 transactional execution. The metric reports a transaction count by summing completed and aborted transaction counters.

## Important APIs/Data Structures
The file contains a single metric object with `BriefDescription`, `MetricName`, and `MetricExpr`. `MetricName` is `transaction`. `MetricExpr` is a sum of five raw event aliases: `TX_C_TEND`, `TX_NC_TEND`, `TX_NC_TABORT`, `TX_C_TABORT_SPECIAL`, and `TX_C_TABORT_NO_SPECIAL`.

## Control Flow
Perf evaluates this expression through its metric engine after resolving and collecting the referenced raw events. Unlike the z17 transaction metrics, this expression does not include a `has_event(...)` guard, so all referenced transaction events must be available for normal metric resolution.

## Dependencies
The metric depends directly on transaction aliases from `cf_zec12/extended.json`. It also depends on perf's metric-expression parser and arithmetic evaluator. There are no unit fields because this is a derived metric, not a raw event definition.

## Integration Points
The metric integrates with perf metric selection, such as metric display in `perf stat`. It gives users a compact transaction count without requiring them to manually sum the five transaction-related raw events.

## Risks
The absence of `has_event` fallback makes the metric less tolerant of missing raw events. Any rename or removal of a referenced `TX_*` event breaks this metric. The metric is a simple sum and does not distinguish completed from aborted transactions, so users need raw counters for deeper interpretation.

## Test/Build Signals
Validation should include JSON parsing and metric-expression parsing. A generated perf build should confirm that all five referenced transaction events resolve for zEC12. Runtime smoke testing should select the `transaction` metric on a zEC12-capable event map.
