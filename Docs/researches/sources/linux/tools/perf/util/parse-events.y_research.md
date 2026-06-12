# Research: sources/linux/tools/perf/util/parse-events.y

## Purpose
`parse-events.y` is the bison grammar for perf event expressions. It defines how token streams become event lists, event groups, tracepoints, breakpoints, numeric/raw events, PMU events, modifiers, and config-term lists.

## Important APIs/data structures
The grammar uses a pure parser with parse parameters for `parse_events_state` and scanner. It defines semantic union members for strings, numbers, modifiers, term types, event lists, term lists, single terms, and tracepoint name pairs. Helpers `alloc_list` and `free_list_evsel` manage temporary evsel lists. Destructors free strings, term lists, and evsel lists on parse abort.

## Control flow
`start` dispatches between event parsing and term-only parsing. `groups`, `group`, and `events` build comma-separated event/group lists. `event_pmu` resolves PMU names or event names through `parse_events_multi_pmu_add_or_add_pmu` and `parse_events_multi_pmu_add`. Legacy productions handle `mem:` breakpoints, `sys:event` tracepoints, `type:config` numeric events, and raw `rNNN` events. `event_term` creates typed or user config terms for later semantic validation.

## Dependencies
The grammar depends on PMU/evsel/parse-events declarations, generated token definitions, Linux compiler/types, and semantic functions implemented in `parse-events.c`.

## Integration points
It is generated into parser code included by `parse-events.c` through `parse-events-bison.h`. Grammar actions are responsible for transferring ownership of allocated strings/lists to semantic helpers or freeing them on error.

## Risks
Memory ownership and error abort paths are the main risks. Event names are sometimes used as default evsel names after parsing, so changes to `PE_EVENT_NAME` handling affect display output. Grammar ambiguity around optional `sep_dc`, PMU configs, and legacy tracepoint/numeric forms can create surprising parse precedence.

## Test/build signals
Bison generation must succeed without new conflicts. Runtime parser tests should cover named groups, unnamed groups, event modifiers, group modifiers, PMU aliases, tracepoints, raw/numeric events, breakpoints, term-only parsing, and error messages for unrecognized input.
