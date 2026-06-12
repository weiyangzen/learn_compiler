# Research: sources/linux/tools/perf/util/srccode.h

## Purpose

`srccode.h` declares source-code lookup state and the line-slice lookup function used by perf source display paths.

## Important APIs and Data Structures

`struct srccode_state` stores the current source filename and line number for consumers that keep display state. `srccode_state_init()` initializes that state to no file and line zero. The header declares `srccode_state_free()` and `find_sourceline(char *fn, unsigned line, int *lenp)`.

## Control Flow

Callers initialize a `srccode_state`, update it as they move through source locations, and eventually free any state-owned storage through `srccode_state_free()`. For actual text, callers invoke `find_sourceline()`, which returns a non-terminated slice and fills in the slice length.

## Dependencies

The header is intentionally minimal and does not include external headers. It relies on standard C types already visible to the including translation unit.

## Integration Points

This header connects source-line resolution to source-code rendering. `srccode.c` implements the file cache, while annotation or UI code uses the state object and line lookup to print source snippets.

## Risks

The contract explicitly says the returned line is not NUL-terminated. Callers that pass it to string functions without the length can read past the line. The ownership contract for `srccode_state_free()` is declared here but implemented elsewhere, so state users need to follow the expected allocation pattern for `srcfile`.

## Test and Build Signals

Build signals include all source-view users compiling with the header. Runtime signals include correct initialization, freeing state without leaks, and displaying source lines using explicit lengths.
