# Research: sources/linux/tools/perf/trace/beauty/eventfd.c

## Purpose
This file formats `eventfd` flag arguments for perf trace, converting `EFD_*` bits into symbolic strings.

## Important APIs/data structures
It provides fallback definitions for `EFD_SEMAPHORE`, `EFD_NONBLOCK`, and `EFD_CLOEXEC`. The local formatter `syscall_arg__scnprintf_eventfd_flags()` is aliased as `SCA_EFD_FLAGS`.

## Control flow
The formatter reads `arg->val` into `flags`. If the value is zero, it prints `NONE`. Otherwise it checks each known flag, appends the flag name with optional `EFD_` prefix and `|` separators, clears consumed bits, and appends any remaining unknown bits in hex.

## Dependencies
The file assumes it is included or compiled in a context where `struct syscall_arg`, `scnprintf()`, and `size_t` are defined, normally through perf trace beauty infrastructure.

## Integration points
`SCA_EFD_FLAGS` can be referenced by syscall argument tables for `eventfd`/`eventfd2` flag parameters.

## Risks
New eventfd flags require updates or they will be emitted as raw hex. The file defines a static formatter without including `beauty.h` itself, so it relies on inclusion context in the perf build.

## Test/build signals
Build success confirms the formatter is included in the expected context. Runtime validation is output such as `SEMAPHORE|CLOEXEC` or `EFD_SEMAPHORE|EFD_CLOEXEC` depending on prefix settings.
