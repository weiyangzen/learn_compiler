# Research: sources/linux/tools/perf/util/metricgroup.h

## Purpose
`metricgroup.h` declares the metric-group API and the data structures that connect parsed metric expressions to perf events. It is the public contract for code that requests metrics, stores metric metadata in an evlist, and later evaluates or displays metric values.

## Important APIs/data structures
`struct metric_event` keys an rbtree node by `struct evsel *`, marks whether the metric came from the Default group, and owns a list of `metric_expr` entries. `struct metric_ref` records referenced metric name/expression pairs for nested metric expressions. `struct metric_expr` stores the expression string, optional threshold, display name, unit, referenced metrics, associated event array, runtime parameter, and default-group name. Public functions include lookup/init/exit helpers for the rbtree, metric group parsing, test parsing, table iteration, existence checks, topdown-level discovery, architecture runtime parameter lookup, and cgroup metric-event copying.

## Control flow
Consumers initialize an `rblist` with `metricgroup__rblist_init`, call a parser such as `metricgroup__parse_groups`, and then inspect `metric_event` entries attached to evsels during stat display. Cleanup is driven by `metricgroup__rblist_exit`, which delegates element destruction to the implementation.

## Dependencies
The header depends on Linux list and rbtree primitives plus generated PMU metric definitions from `pmu-events/pmu-events.h`. It forward-declares perf types such as `evlist`, `evsel`, `rblist`, `cgroup`, and option/callback structures to keep include cost lower.

## Integration points
This header is consumed by perf stat metric parsing/display code and by cgroup/stat cloning code. Its structures are intentionally shared because metric calculation needs the expression text and the exact evsels collected for the metric.

## Risks
Most string fields in `metric_expr` point to PMU table storage while `metric_name`, `metric_refs`, and `metric_events` may be dynamically allocated by the implementation. Callers must not free these structures directly. The event-array contract is null-terminated and must remain aligned with the evlist that owns the evsels.

## Test/build signals
Compilation validates PMU metric table type compatibility. Runtime confidence comes from metric parsing tests, `perf stat -M`, cgroup metric runs, and leak/error-path testing around `metricgroup__rblist_exit`.
