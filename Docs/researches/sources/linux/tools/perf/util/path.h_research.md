# Research: sources/linux/tools/perf/util/path.h

## Purpose
`path.h` declares common path formatting and filesystem type helpers for perf utility code.

## Important APIs/data structures
The header declares `mkpath`, `path__join`, `path__join3`, `is_regular_file`, `is_directory`, and `is_directory_at`. It includes `<stdarg.h>`, `<dirent.h>`, `<stdbool.h>`, and `<stddef.h>` for signatures.

## Control flow
Callers pass fixed buffers to formatting/join helpers or filesystem paths/dirents to type-check helpers. The implementation performs stat-based checks.

## Dependencies
It depends on standard C and POSIX directory types. The implementation uses Linux kernel formatting helpers through `cache.h`.

## Integration points
Included by perf code that constructs paths or scans directories across procfs, sysfs, cache, and build-id locations.

## Risks
The API is buffer-oriented and returns truncated lengths or adjusted pointers; callers must size buffers and check return values where truncation matters.

## Test/build signals
Compile coverage validates signatures. Runtime tests should exercise path joins and stat helpers on files, directories, nonexistent paths, and relative directory fds.
