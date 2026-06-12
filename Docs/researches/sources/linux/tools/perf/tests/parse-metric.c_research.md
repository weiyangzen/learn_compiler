# Research: sources/linux/tools/perf/tests/parse-metric.c

## Purpose
This file tests parsing and evaluation of perf metric expressions from the test PMU metrics table. It validates individual metrics, metric groups, recursive metric failure detection, and runtime-stat loading.

## Important APIs/data structures
Important structures include `struct evlist`, `struct evsel`, `struct value`, `struct metric_event`, `struct metric_expr`, and `struct pmu_metrics_table`. APIs include `find_core_metrics_table()`, `metricgroup__parse_groups_test()`, `evlist__alloc_stats()`, `evlist__alloc_aggr_stats()`, `metricgroup__lookup()`, and `test_generic_metric()`.

## Control flow
`__compute_metric()` creates an evlist mapped to CPU 0, parses requested metrics from the `testarch/testcpu` table, allocates stats, loads fake counts into each evsel by name, and computes one or two named metric expressions. Top-level tests cover IPC, frontend bound SMT, cache miss cycles, DCache L2 hit/miss ratios, recursion failures, memory bandwidth, and a metric group containing IPC plus cache miss cycles.

## Dependencies
It depends on the generated/static PMU metrics test table, metricgroup parsing, expression evaluation, evlist stat allocation, CPU maps, and PMU utilities.

## Integration points
This validates the path used by `perf stat -M` style metric selection: metric names expand into events, event counts are collected, and expressions are evaluated into ratios or bandwidths.

## Risks
The test compares doubles with exact equality, so chosen formulas must remain exactly representable enough for current evaluation behavior. It relies on metric names and event names in the test PMU table staying stable.

## Test/build signals
Registered as `DEFINE_SUITE("Parse and process metrics", parse_metric)`. Failures identify metric parse errors, recursion detection failures, or wrong computed ratio values.
