# Research: sources/linux/tools/perf/util/evsel_config.h

## Purpose
`evsel_config.h` defines the per-event configuration-term representation attached to `evsel::config_terms`. These terms preserve parser-level event modifiers until `evsel__config` applies them to `perf_event_attr` and evsel metadata.

## Important APIs and Data Structures
- `enum evsel_term_type` enumerates supported terms: period, frequency, time sampling, callgraph, user stack, inherit, max stack/events, overwrite, driver config, branch sampling, percore, AUX output/action/sample size, user-changed config fields, and ratio-to-previous.
- `struct evsel_config_term` stores the term list node, type, ownership flag for string values, a union of typed values, and a `weak` flag for defaults that user options can override.
- `__evsel__get_config_term` and the `evsel__get_config_term` macro provide lookup by term type.

## Control Flow
Event parsing allocates and links terms onto an evsel. Later, `evsel__apply_config_terms` in `evsel.c` iterates the list and updates `perf_event_attr`, callchain parameters, branch parsing, max-events state, AUX flags, or ratio-to-previous behavior. Freeing is handled through `free_config_terms`.

## Dependencies
The header needs Linux list support through users of `struct list_head`, Linux integer types, and `stdbool.h`. It forward-declares `struct evsel` and leaves application logic to `evsel.c`.

## Integration Points
The file sits between parse-events/per-event modifier parsing and the evsel configuration path. PMU format code also uses the user-changed config term types to avoid overwriting explicit user bit changes.

## Risks
The union requires callers to read the member matching `type`; mismatches are silent C bugs. String ownership depends on `free_str`, so copy/free code must keep that flag correct. Adding a term requires updates in parsing, cloning, applying, and freeing paths.

## Test and Build Signals
Useful signals are parser tests for event modifiers, perf record tests for callgraph/branch/stack terms, perf stat tests for percore and ratio terms, and builds that catch enum switch omissions or missing includes.
