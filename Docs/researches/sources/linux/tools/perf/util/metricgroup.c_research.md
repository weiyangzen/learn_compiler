# Research: sources/linux/tools/perf/util/metricgroup.c

## Purpose
`metricgroup.c` turns PMU metric definitions from generated JSON tables into concrete `evsel` events and metric expressions for `perf stat`. It handles metric/group matching, recursive metric references, expression ID extraction, event grouping policy, event sharing/merging, and attachment of `metric_expr` records to the evlist metric-event rbtree.

## Important APIs/data structures
The main public APIs are `metricgroup__parse_groups`, `metricgroup__parse_groups_test`, `metricgroup__for_each_metric`, `metricgroup__has_metric_or_groups`, `metricgroups__topdown_max_level`, `metricgroup__lookup`, `metricgroup__rblist_init`, `metricgroup__rblist_exit`, and `metricgroup__copy_metric_events`. Internal `struct metric` is the build-time representation: it owns an expression parse context, PMU/name/modifier metadata, thresholds, referenced metrics, grouping decisions, and an optional parsed evlist. `struct metric_event` and `struct metric_expr` are declared in the header and stored in an `rblist` keyed by display `evsel`.

## Control flow
Metric parsing starts by finding the active PMU metrics table, then `parse_groups` builds a `metric_list` from the requested comma-separated names. `add_metric` and `__add_metric` parse metric expressions with `expr__find_ids`, detect recursive metric references through a stack of `visited_metric` nodes, and call `resolve_metric` for referenced metric names. The metrics are sorted by event count, optional combined contexts are built for shareable events, and `parse_ids` formats an event string for `__parse_events`. `setup_metric_events` maps parsed evsels back to metric IDs, `pick_display_evsel` chooses the display trigger, and a `metric_expr` is linked under the relevant `metric_event`.

## Dependencies
This file depends heavily on perf utility modules: `evlist`, `evsel`, `expr`, `pmu`, `pmus`, `pmu-events`, `parse-events`, `rblist`, `strbuf`, `tool_pmu`, `smt`, `cgroup`, and `hashmap`. Runtime behavior also depends on sysfs/PMU discovery and NMI watchdog/SMT state.

## Integration points
It is the bridge between metric metadata and event parsing. `metricgroup__parse_groups` is used by stat paths to append events to an evlist and populate `evlist->metric_events`. It calls parse-events with generated strings containing `metric-id=...`; those IDs are decoded afterward. Cgroup duplication uses `metricgroup__copy_metric_events` to remap old metric expressions onto cloned evsels by index.

## Risks
Metric expression recursion, partial event sharing, hybrid PMU filtering, encoded metric IDs, and event grouping constraints are high-risk areas. Memory ownership is split between table strings, duplicated names/modifiers, evlists, and metric refs, so error paths must avoid leaks and double frees. Hardware-sensitive grouping can silently change multiplexing behavior, and missing PMU events surface as parse failures rather than table validation failures.

## Test/build signals
Useful signals include `perf test` metric-expression/PMU tests, `metricgroup__parse_groups_test` with fake PMUs, `perf stat -M ...`, default metric group runs, hybrid PMU systems, cgroup stat runs, and builds with generated `pmu-events` tables. Warnings about NMI watchdog constraints and parse-events errors are direct runtime diagnostics.
