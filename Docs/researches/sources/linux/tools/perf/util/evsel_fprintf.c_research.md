# Research: sources/linux/tools/perf/util/evsel_fprintf.c

## Purpose
`evsel_fprintf.c` provides user-facing formatting helpers for event selectors and sample symbol/callchain output. It prints evsel names, optional event attributes, tracepoint fields, callchain frames, symbols, DSOs, offsets, and source-line information.

## Important APIs and Data Structures
- `evsel__fprintf` prints a single evsel or group display according to `struct perf_attr_details`.
- `sample__fprintf_callchain` prints committed callchain cursor entries with options from `EVSEL__PRINT_*` flags.
- `sample__fprintf_sym` prints either a full callchain or a single sample location.
- Internal `comma_fprintf` and `__print_attr__fprintf` implement compact attribute field output for `perf_event_attr__fprintf`.
- The implementation uses `struct perf_sample`, `struct callchain_cursor`, `struct callchain_cursor_node`, `struct addr_location`, `struct symbol`, `struct map`, and optional traceevent fields.

## Control Flow
`evsel__fprintf` first handles grouped event display: non-leaders produce no output, leaders print `{leader,member...}` when needed. Otherwise it prints the event name, then either verbose attributes, frequency/period, or tracepoint field names. `sample__fprintf_callchain` commits the cursor, walks entries until exhausted or a stop-list symbol is reached, and conditionally prints IPs, symbols, DSO names, srclines, arrows, and inline markers. `sample__fprintf_sym` delegates to callchain printing when a cursor exists; otherwise it formats the current sample address location directly.

## Dependencies
The file depends on evsel naming/group helpers, attr formatting, callchain cursor APIs, maps, symbols, DSO formatting, source-line lookup, string lists, and optional libtraceevent format structures.

## Integration Points
Perf report/script/annotate-style output paths use these helpers to render event selectors and sample locations. `perf_event_attr__fprintf` calls back into this file for verbose attribute printing. Tracepoint event display integrates through `evsel__tp_format`.

## Risks
Output flags interact in many combinations, so formatting changes can affect scripts or tests that compare text. Callchain cursor ownership is external; this file assumes the cursor is prepared and can be committed/advanced. Map and symbol references must be released correctly through `addr_location__exit`. Tracepoint field output only exists under `HAVE_LIBTRACEEVENT`.

## Test and Build Signals
Build with and without libtraceevent. Runtime signals include `perf evlist` output, `perf report/script` callchain rendering, DSO offset display, source-line display, inline frame display, and verbose event attribute output.
