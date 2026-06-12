# Research: sources/linux/tools/perf/util/evsel_fprintf.h

## Purpose
`evsel_fprintf.h` declares formatting controls and APIs for printing evsels, sample symbols, callchains, and perf event attributes.

## Important APIs and Data Structures
- `struct perf_attr_details` selects frequency, verbose attributes, event-group formatting, forced output, and trace-field output.
- `EVSEL__PRINT_*` bit flags select IP, symbol, DSO, symbol offset, one-line output, source line, unknown-as-address behavior, callchain arrows, ignored-symbol skipping, and DSO offset printing.
- Public functions are `evsel__fprintf`, `sample__fprintf_callchain`, `sample__fprintf_sym`, and `perf_event_attr__fprintf`.
- `attr__fprintf_f` is the callback type used when formatting individual `perf_event_attr` fields.

## Control Flow
Callers construct `perf_attr_details` or print-option bitmasks, then call the formatter with an evsel or sample context and a `FILE *`. The implementation decides which fields to render based on these flags.

## Dependencies
The header depends only on standard `stdio.h`/`stdbool.h` plus forward declarations for perf sample, event attribute, callchain cursor, address location, and string list types.

## Integration Points
Perf command output paths include this header to share event and sample formatting behavior. The attribute callback type connects this interface to the separate perf-event-attr formatting implementation.

## Risks
Print flag values are ABI-like within the perf source tree; reusing bits or changing meanings can alter output across commands. The include guard closing comment names `__PERF_EVSEL_H`, which is harmless but misleading.

## Test and Build Signals
Text-output tests for perf evlist/report/script are the strongest signal. Builds should catch missing forward declarations when formatter signatures change.
