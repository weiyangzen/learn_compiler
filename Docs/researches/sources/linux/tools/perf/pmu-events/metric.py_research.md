# Research: sources/linux/tools/perf/pmu-events/metric.py

## Purpose
`metric.py` provides the expression model and JSON serialization helpers used by PMU metric generators. It can load known events, validate event references, parse perf JSON metric formulas, simplify expressions, and emit metric/group JSON.

## Important APIs and Data Structures
Global sets track PMUs, events, experimental events, and all-model event names. Core classes are `Expression`, `Operator`, `Select`, `Function`, `Event`, `MetricRef`, `Constant`, `Literal`, `Metric`, and `MetricGroup`. Helpers include `min`, `max`, `d_ratio`, `source_count`, `has_event`, `strcmp_cpuid_str`, `ParsePerfJson()`, and `RewriteMetricsInTermsOfOthers()`.

## Control Flow
Generators call `LoadEvents()` to populate validation sets, then construct expression trees through Python operators and helper functions. `Metric` simplifies expressions and marks descriptions experimental if needed. `ParsePerfJson()` tokenizes event-looking strings, repairs literals and keywords, rewrites Python ternaries into `Select`, evaluates into expression objects, and returns an expression tree.

## Dependencies
It uses `ast`, `decimal`, `json`, `os`, `re`, and Python typing support. It is consumed by `intel_metrics.py`, `jevents.py`, and `metric_test.py`.

## Integration Points
Metric generators rely on this file for expression construction. `jevents.py` uses it to parse and rewrite metric formulas read from JSON before emitting C tables. The serialized strings must match perf's metric parser expectations.

## Risks
`ParsePerfJson()` uses `eval()` after regex rewriting, so correctness depends on tightly controlled inputs and rewrite rules. Operator precedence is deliberately aligned with perf's expression parser rather than Python, making maintenance subtle. Broad event validation can either reject valid PMU encodings or miss malformed ones.

## Test and Build Signals
`metric_test.py` directly exercises operator formatting, precedence, ternary parsing, simplification, Python round-tripping, and metric rewriting. Downstream generation and perf metric parsing provide integration coverage.
