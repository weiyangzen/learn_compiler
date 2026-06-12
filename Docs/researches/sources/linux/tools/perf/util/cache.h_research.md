# Research: sources/linux/tools/perf/util/cache.h

## Purpose
Provides small shared command/path/cache-related declarations and constants for perf utilities.

## Important APIs/data structures
- Command/environment constants for exec path, debugfs, tracefs, and pager handling.
- `split_cmdline()` and `mkpath()` prototypes.
- `alloc_nr(x)` growth macro.
- `is_absolute_path()` inline helper.

## Control flow
Only `is_absolute_path()` has executable behavior, returning whether a path starts with `/`.

## Dependencies
Includes perf UI/pager headers, `strbuf.h`, and Linux compiler/string helpers.

## Integration points
Used by perf command parsing, path construction, and allocation-growth code.

## Risks
`is_absolute_path()` assumes non-null path input. Environment constant changes affect command-line integration.

## Test/build signals
Compilation across perf utilities and path helper tests for absolute/relative paths are sufficient signals.
