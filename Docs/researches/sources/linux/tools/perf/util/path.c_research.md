# Research: sources/linux/tools/perf/util/path.c

## Purpose
`path.c` provides small path construction and filesystem type helpers used by perf utility code.

## Important APIs/data structures
Public functions are `mkpath`, `path__join`, `path__join3`, `is_regular_file`, `is_directory`, and `is_directory_at`. `cleanup_path` is an internal helper that strips a leading `./` and repeated slashes after it.

## Control flow
`mkpath` formats into a caller-provided buffer using `vsnprintf`, replaces overlong results with `"/bad-path/"`, and returns the cleaned path pointer. Join helpers concatenate two or three path components with conditional slashes. File type helpers call `stat` or `fstatat` and test `S_ISREG`/`S_ISDIR`.

## Dependencies
It depends on `path.h`, `cache.h`, Linux `scnprintf`, standard stat/dirent/unistd APIs, and `PATH_MAX`.

## Integration points
Other perf utilities use these helpers for constructing sysfs/procfs/build-id/cache paths and for directory traversal where `dirent.d_type` may be unknown.

## Risks
`mkpath` may return a pointer inside the caller's buffer rather than the buffer start after cleanup. `path__join` and `path__join3` do not normalize empty middle components beyond conditional slash insertion. `mkpath` uses `strncpy` on overflow and assumes the fallback fits.

## Test/build signals
Tests should cover leading `./`, empty components, overflow behavior, regular file detection, directory detection with `DT_UNKNOWN`, and `fstatat` relative directory checks.
