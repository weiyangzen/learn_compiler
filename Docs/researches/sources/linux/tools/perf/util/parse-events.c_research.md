# Research: sources/linux/tools/perf/util/parse-events.c

## Purpose
`parse-events.c` is the semantic implementation behind perf's event parser. It converts parsed event syntax into `evsel` objects, configures `perf_event_attr`, resolves PMU aliases and tracepoints, applies modifiers and filters, fixes grouping across PMUs, and reports parse errors.

## Important APIs/data structures
Public entry points include `__parse_events`, `parse_event`, `parse_events_option`, `parse_events_option_new_evlist`, `parse_events_terms`, `parse_filter`, `parse_uid_filter`, `exclude_perf`, `parse_events_add_tracepoint`, `parse_events_add_numeric`, `parse_events_add_breakpoint`, `parse_events_multi_pmu_add`, `parse_events_multi_pmu_add_or_add_pmu`, `parse_events__modifier_event`, `parse_events__modifier_group`, and term/error lifecycle helpers. Key structures from the header are `parse_events_state`, `parse_events_term`, `parse_events_terms`, `parse_events_modifier`, and `parse_events_error`.

## Control flow
The top-level scanner/parser path is `__parse_events` -> `parse_events__scanner` -> generated flex/bison parser -> semantic add functions. Numeric, raw, breakpoint, tracepoint, and PMU/alias forms each build one or more evsels. PMU events are configured in stages: copy terms, convert raw aliases, apply hardcoded config terms, resolve PMU aliases, collect user-change metadata, call `perf_pmu__config`, and create the evsel. After parsing, `parse_events__sort_events_and_fix_groups` computes group PMU names, sorts by original/group/PMU ordering, inserts required architecture events, and repairs group leaders so groups do not illegally span PMUs.

## Dependencies
The file depends on generated `parse-events-bison.h` and `parse-events-flex.h`, perf `evlist`/`evsel`, PMU discovery/configuration, tracepoint PMUs, CPU maps, BPF filters, branch option parsing, UI warnings, stat config, and kernel perf event constants.

## Integration points
Metric parsing calls `__parse_events` on generated event strings. Command-line `-e` parsing uses `parse_events_option`. Filter options operate on the most recently parsed event group through `foreach_evsel_in_last_glob`. PMU alias code receives term lists and returns scale/unit/snapshot metadata that is stored on evsels.

## Risks
This file is high-risk because small syntax or grouping changes affect many perf commands. Ownership of term strings, config-term lists, evsel names, and error entries is subtle. Hybrid PMU wildcard expansion, extended hardware type encoding, forced architecture grouping, and tracepoint glob expansion can change event counts and ordering. Error handling intentionally splices partially parsed lists into evlists for cleanup, so callers must destroy evlists on failure.

## Test/build signals
Strong signals include parser unit tests, `perf test parse-events`, `perf list` compatibility, `perf stat -e` with hardware/software/raw/cache/PMU aliases, tracepoint glob parsing, breakpoint events, hybrid PMU systems, `--filter`, `--uid`, and stat regrouping warnings. Build must regenerate and include flex/bison outputs correctly.
