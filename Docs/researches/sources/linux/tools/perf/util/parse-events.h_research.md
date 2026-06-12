# Research: sources/linux/tools/perf/util/parse-events.h

## Purpose
`parse-events.h` declares the event parsing contract for perf. It exposes parser entry points, semantic helper APIs used by the grammar, parse-term structures, modifier representation, and parse error management.

## Important APIs/data structures
`enum parse_events__term_val_type` distinguishes numeric and string term values. `enum parse_events__term_type` enumerates supported terms such as `config`, `name`, `period`, `branch_type`, `call-graph`, `metric-id`, `raw`, `cpu`, and legacy hardware/cache config markers. `struct parse_events_term` stores one parsed config term plus location/error metadata. `struct parse_events_state` carries parser output lists, scanner start token, fake PMU/tracepoint flags, PMU filter, and parser behavior flags. `struct parse_events_modifier` stores modifier bits. The header also declares event add functions called by bison actions and user-facing parser/filter/error functions.

## Control flow
External code calls `parse_events_option`, `parse_events_option_new_evlist`, `parse_event`, or `__parse_events`. The generated grammar calls helper functions declared here to add concrete event types and apply modifiers. Term-only parsing uses `parse_events_terms` with the scanner start token set to `PE_START_TERMS`.

## Dependencies
The header depends on Linux list/types, Linux perf event definitions, bool/string/sys types, and forward declarations for perf data structures. It is shared by C implementation, flex scanner, and bison grammar.

## Integration points
This is the central interface between CLI option parsing, metricgroup-generated event strings, PMU alias handling, tracepoint parsing, and filter application. The term enum must stay synchronized with lexer keyword recognition and error-string formatting.

## Risks
Adding or reordering term types requires updating lexer rules, string conversion, availability checks, and semantic validation. The structures contain unions and owned strings, so callers must use provided delete/exit helpers. Some fields are parser-internal but exposed for generated parser integration.

## Test/build signals
Build failures in generated parser/scanner are immediate signals of mismatch. Runtime parser tests should cover every term type, modifier structure, error printing, fake PMU mode, and stat-only shrinked config terms.
