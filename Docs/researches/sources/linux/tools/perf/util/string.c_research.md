# Research: sources/linux/tools/perf/util/string.c

## Purpose

`string.c` provides perf-specific string helpers: size parsing, glob matching, lazy matching, tail comparison, trace-filter expression construction, escape/quote-aware scanning and duplication, hex conversion, and character replacement.

## Important APIs and Data Structures

Public APIs include `perf_atoll()`, `strglobmatch()`, `strglobmatch_nocase()`, `strlazymatch()`, `strtailcmp()`, `asprintf_expr_inout_ints()`, `strpbrk_esc()`, `strpbrk_esq()`, `strdup_esc()`, `strdup_esq()`, `hex()`, and `strreplace_chars()`. Global constant strings `graph_dotted_line` and `dots` provide long repeated divider text.

## Control Flow

`perf_atoll()` parses a decimal value followed by optional byte units. Glob matching recursively handles `*`, `?`, bracket classes, escapes, optional case-insensitivity, and optional whitespace ignoring. Escape-aware scanning skips stop characters after unconsumed backslashes, while quote-aware scanning skips quoted regions. Duplication helpers copy strings while removing escape characters and, for quoted strings, stripping matching quotes. Expression construction prints equality or inequality clauses joined by OR or AND.

## Dependencies

The file depends on `string2.h`, Linux kernel/string/ctype helpers, and stdlib allocation and conversion functions.

## Integration Points

`strfilter.c` uses `strglobmatch()` for rule evaluation. Trace-event filtering code can use `asprintf_expr_inout_ints()` and PID wrappers from the header. Option parsers and utility code use escape-aware scanning for comma or separator handling.

## Risks

`perf_atoll()` returns `-1` on parse errors, so valid negative inputs are not supported. Glob matching is recursive for `*` and can be expensive on adversarial patterns. `hex()` assumes callers pass a valid hex digit; non-hex alphabetic input can produce values above 15. `strreplace_chars()` copies one extra byte before replacement and relies on subsequent writes to produce the final string, so edge cases deserve focused tests. Returned strings are heap allocated and must be freed.

## Test and Build Signals

Signals include unit tests for unit suffix parsing, glob wildcards/classes/escapes/case-insensitive matching, lazy whitespace matching, tail comparisons, expression generation for in/not-in integer sets, escaped and quoted separator scanning, quote error handling, hex digit conversion, and character replacement with shorter, equal, and longer replacement strings.
