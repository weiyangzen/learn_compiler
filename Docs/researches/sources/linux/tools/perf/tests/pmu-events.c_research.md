# Research: sources/linux/tools/perf/tests/pmu-events.c

## Purpose
Validates generated PMU JSON event tables, alias creation, metric expression parsing, fake-PMU parsing, and metric threshold parsing.

## Important APIs/Data Structures
Important structures include `perf_pmu_test_event`, `perf_pmu_test_pmu`, and `metric`. Key functions include `compare_pmu_events()`, `compare_alias_to_test_event()`, `test__pmu_event_table()`, `__test_core_pmu_event_aliases()`, `__test_uncore_pmu_event_aliases()`, `test__aliases()`, `metric_parse_fake()`, and the parsing callbacks.

## Control Flow
The suite first compares generated test architecture/system event tables against hard-coded expected events. It then constructs fake core and uncore PMUs, adds generated aliases, and checks that expected aliases can be found. Metric tests parse and evaluate real generated expressions against synthetic values, including escaped event syntax and threshold formulas.

## Dependencies
Depends on generated `../pmu-events/pmu-events.h`, perf PMU scanners, metricgroup parsing, expression parsing, evlist/stat allocation, hashmaps, and fake PMU parse support.

## Integration Points
Registered as `PMU JSON event tests`. It is a central guard for the JSON-to-C generation pipeline and for command-line metric parsing semantics.

## Risks
Hard-coded expected events must stay in sync with the test JSON fixtures. Metric expression parsing uses fake values, so it checks syntactic/evaluation robustness rather than hardware accuracy.

## Test/Build Signals
The five test cases check table sanity, aliases, normal metric parsing, fake-PMU metric parsing, and threshold parsing. Failures log mismatched fields, missing aliases, or broken metric names.
