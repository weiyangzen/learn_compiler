# Research: sources/linux/tools/perf/pmu-events/metric_test.py

## Purpose
`metric_test.py` is the unit test suite for the PMU metric expression model. It protects parser, formatter, simplifier, and metric rewrite behavior in `metric.py`.

## Important APIs and Data Structures
The test imports `Constant`, `Event`, `Expression`, `ParsePerfJson`, and `RewriteMetricsInTermsOfOthers`. `TestMetricExpressions` contains tests for binary operators, bracket insertion, perf JSON parsing, if/else expression rewriting, Python round-tripping, simplification, and metric substitution.

## Control Flow
The file defines unittest methods and runs `unittest.main()` when executed directly. Each test builds expression objects or parses strings, then compares `ToPerfJson()` or `ToPython()` output against expected canonical strings.

## Dependencies
It depends on Python `unittest` and `metric.py`. Because `metric.py` treats missing loaded event sets as permissive for single events, tests can use synthetic event names without loading JSON catalogs.

## Integration Points
The suite validates the expression infrastructure used by `intel_metrics.py` and `jevents.py`. Regressions here can affect generated metric JSON and generated C table contents.

## Risks
Coverage is focused on expression mechanics, not full JSON generation or perf runtime parsing. It temporarily monkey-patches `Expression.__eq__` in one test, so test isolation depends on resetting that attribute.

## Test and Build Signals
Run with `python3 sources/linux/tools/perf/pmu-events/metric_test.py` from a context where `metric.py` is importable. Passing tests indicate parser/serializer invariants still hold.
