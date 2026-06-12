# Research: sources/linux/tools/perf/tests/expand-cgroup.c

## Purpose
This file tests perf event expansion across multiple cgroups. It verifies that an existing `evlist` can be multiplied for cgroups `A,B,C` while preserving event names, cgroup attachment, group leader state, and group member counts.

## Important APIs/data structures
The central objects are `struct evlist`, `struct evsel`, `struct cgroup`, and `struct target`. `test_expand_events()` snapshots original event names, calls `evlist__expand_cgroup()`, and checks resulting `evsel->cgrp->name` values. Setup paths exercise `evlist__new_default()`, `parse_events()`, `parse_libpfm_events_option()`, `find_core_metrics_table()`, and `metricgroup__parse_groups_test()`.

## Control flow
`test__expand_cgroup_events()` runs four scenarios: default events, explicit grouped events, libpfm events, and metric-derived events. Each scenario creates an `evlist`, populates it, passes it into `test_expand_events()`, and then deletes it. The helper records original ordering and group metadata before expansion, then expects output order grouped by cgroup with original event order repeated per cgroup.

## Dependencies
The test depends on perf cgroup, event-list, parser, metric, libpfm, and target utilities. Libpfm support is optional at runtime; an empty evlist after libpfm parsing is treated as not enabled.

## Integration points
This validates `evlist__expand_cgroup()` behavior for event sources used by perf record/stat setup: default software/hardware events, parser-created groups, libpfm event options, and metric expansion.

## Risks
The test mutates global `symbol_conf.event_group`, so suite ordering or missing reset behavior can affect later parser/group tests. It assumes cgroup names can be represented without actual cgroup filesystem setup because expansion attaches names at the evsel layer.

## Test/build signals
Registered as `DEFINE_SUITE("Event expansion for cgroups", expand_cgroup_events)`. Failures surface as `TEST_ASSERT_EQUAL` or debug messages about event count, event name, cgroup name, or group metadata mismatch.
