# Research: sources/linux/tools/perf/util/string2.h

## Purpose

`string2.h` declares perf's extended string utility API and shared divider-string constants.

## Important APIs and Data Structures

The header exposes `graph_dotted_line`, `dots`, numeric parsing through `perf_atoll()`, glob helpers, `strisglob()`, `strtailcmp()`, integer expression builders, tracepoint PID filter construction, escape/quote-aware search and duplication helpers, `hex()`, and `strreplace_chars()`.

## Control Flow

There is little header-side control flow beyond inline wrappers. `strisglob()` checks for glob metacharacters, while `asprintf_expr_in_ints()` and `asprintf_expr_not_in_ints()` specialize `asprintf_expr_inout_ints()` for inclusion and exclusion expressions.

## Dependencies

The header depends on Linux string and type definitions, sys/types for `pid_t`, stddef, and standard string declarations.

## Integration Points

This is the shared include for perf utilities needing glob matching, option parsing, tracepoint filter generation, and escape-aware string handling. `strfilter.c` directly depends on it for matching semantics.

## Risks

Many functions return heap-allocated strings, but ownership is only implied by the API names and comments. `strisglob()` treats any `*`, `?`, or `[` as glob syntax without considering escaping. Callers must validate input before passing characters to `hex()`.

## Test and Build Signals

Signals include direct inclusion from C and C++-sensitive build contexts, inline wrapper behavior, ownership checks for allocated strings, and consistency between declarations and `string.c`.
