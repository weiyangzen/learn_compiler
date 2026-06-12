# Research: sources/linux/tools/perf/util/fncache.h

## Purpose
`fncache.h` declares the file-availability cache API.

## Important APIs and Data Structures
- `bool file_available(const char *name)` returns whether a path is readable, using the cache implemented in `fncache.c`.
- The header has only an include guard and the function declaration.

## Control Flow
Callers include this header and invoke `file_available`; all cache initialization, lookup, and update logic is hidden in the implementation.

## Dependencies
The declaration uses `bool` but does not include `stdbool.h`, so including files must already define it.

## Integration Points
This is the public surface for perf utility code that wants cached file readability checks.

## Risks
The missing `stdbool.h` include creates include-order sensitivity. The interface does not expose invalidation, so callers must tolerate stale answers.

## Test and Build Signals
Compile users with strict include ordering to catch missing `bool` definitions. Runtime signals come from `fncache.c` tests around readable/unreadable files and stale-cache expectations.
