# Research: sources/linux/tools/testing/selftests/mm/mlock2.h

## Purpose
This header provides local helper routines used by the mlock2 selftests. It wraps the `mlock2` syscall and locates the `/proc/self/smaps` entry containing a given address.

## Important APIs/data structures
`mlock2_()` calls `syscall(__NR_mlock2, start, len, flags)` and normalizes a nonzero syscall return into `-1` with `errno` set. `seek_to_smaps_entry()` opens `/proc/self/smaps`, parses VMA header lines, and returns a `FILE *` positioned at the matching VMA entry.

## Control flow
`mlock2_()` is a small syscall adapter. `seek_to_smaps_entry()` reads smaps line by line, parses address bounds and metadata, returns the open stream when `addr` falls inside a VMA, or closes and returns `NULL` when no match is found.

## Dependencies
The header depends on syscall numbers, `errno`, stdio, stdlib, and the includer providing declarations for `ksft_exit_fail_msg()` and `strerror()`. It also depends on procfs exposing `/proc/self/smaps`.

## Integration points
It is included by `mlock2-tests.c` and `mlock-random-test.c`. The returned `FILE *` lets callers continue scanning within the matching smaps entry for `VmFlags`, `Size`, `Rss`, or `MMUPageSize`.

## Risks
Because it is a header with `static` functions, each including source gets its own copies. `mlock2_()` treats any nonzero syscall return as an errno value; Linux syscalls normally return `-1` and set `errno` through libc only when using the libc wrapper, so this wrapper's errno normalization is a subtle maintenance point. Smaps parsing assumes standard VMA header formatting.

## Test/build signals
The header has no independent test target. Build success is observed through the mlock2 selftests, and runtime correctness is reflected in their ability to find smaps entries and invoke `mlock2`.
