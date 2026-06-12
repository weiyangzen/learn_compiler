# Research: sources/linux/tools/perf/tests/parse-events.c

## Purpose
This file is a broad regression suite for parsing perf event definition strings. It verifies tracepoints, raw events, numeric events, symbolic hardware/software events, cache events, breakpoints, PMU-qualified events, modifiers, event groups, sample-read modifiers, pinned/exclusive flags, aliases, sysfs PMU events, and event term parsing.

## Important APIs/data structures
Core structures are `struct evlist`, `struct evsel`, `struct parse_events_error`, `struct parse_events_terms`, `struct parse_events_term`, `struct evlist_test`, and `struct terms_test`. Important APIs include `__parse_events()`, `parse_events_terms()`, `evsel__match()`, `evsel__name_is()`, `evlist__nr_groups()`, `evsel__leader()`, `evsel__group_idx()`, `perf_pmus__find_core_pmu()`, `perf_pmus__scan()`, `tracing_events__opendir()`, and PMU sysfs helpers.

## Control flow
Small checker functions assert parsed evlist or evsel attributes for each syntax family. `test__events` and `test__events_pmu` define table-driven event strings with optional validity predicates and checker callbacks. `test_event()` parses one event string with fake tracepoints enabled, handles parser diagnostics and skip conditions, and invokes the checker. `test_events()` substitutes the real core PMU name for `default_core` before running each table entry. Separate paths parse modifier terms, scan all PMU event files from sysfs, and test PMU aliases.

## Dependencies
The suite depends on parse-events, evlist/evsel internals, PMU scanning, tracefs, sysfs PMU event directories, breakpoint constants, filesystem helpers, and platform-specific availability such as `intel_pt`, s390 tracepoints, and PMUs with `acr_mask`.

## Integration points
This is the main parser compatibility test for perf command-line event syntax. It guards behavior used by `perf stat`, `perf record`, and other commands that accept event strings and convert them into evsels.

## Risks
The file encodes many environment-dependent expectations. Tests can skip when trace events are inaccessible or optional PMUs/aliases are unavailable, but sysfs PMU content can still expose parser edge cases. It also depends on multi-core-PMU expansion behavior through `num_core_entries()` and may need updates as hybrid PMU grouping rules evolve.

## Test/build signals
Registered as `suite__parse_events` with six cases: general event parsing, all sysfs PMU events, selected PMU events, sysfs aliases, fake aliased events, and term parsing. Failures include formatted evlist/evsel diagnostics showing the parsed attributes that violated a checker.
