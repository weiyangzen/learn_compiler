# Research: sources/linux/tools/perf/util/cgroup.c

## Purpose
Manages perf cgroup objects, cgroup option parsing, event-list expansion over cgroups, cgroup id lookup, and environment cgroup trees.

## Important APIs/data structures
Exports `cgroup__new`, refcount helpers, `parse_cgroups`, `evlist__expand_cgroup`, env lookup helpers, `read_all_cgroups`, and `cgroup_is_v2`. `struct cgroup_name` is an internal list node used for literal or regex expansion.

## Control flow
Simple parsing assigns each comma-separated cgroup to corresponding events, with a single cgroup duplicated across all events. Expansion mode first saves the original evlist, discovers matching cgroups, clones each evsel per matched cgroup, fixes leader/metric links using temporary `priv` stashes, and splices cloned events back. Runtime lookup stores cgroups in rbtrees keyed by id.

## Dependencies
Depends on perf evlist/evsel/stat/metricgroup/env/rblist, cgroupfs helpers, regex, nftw, file-handle syscalls, rbtrees, and refcounts.

## Integration points
Used by command-line cgroup options, stat metric expansion, perf environment metadata, and aux/sample cgroup id resolution.

## Risks
Global `nr_cgroups` and `cgrp_event_expanded` affect later option handling. Cgroups can disappear during expansion. Regex expansion walks the cgroup filesystem. `read_cgroup_id` is compile-time optional. Error paths must clean cloned evlists and metric rbtrees.

## Test/build signals
Test literal cgroups, empty entries, regex expansion, v1/v2 detection, disappeared cgroups, metric event copying, and builds with and without `HAVE_FILE_HANDLE`.
