# Research: sources/gcc/libiberty/fopen_unlocked.c

## Purpose
Wraps standard stdio open/reopen operations and, where supported, disables internal stream locking for single-threaded callers that want lower overhead.

## Important APIs/Data Structures
Exports `unlock_stream`, `unlock_std_streams`, `fopen_unlocked`, `fdopen_unlocked`, and `freopen_unlocked`. The internal helper `unlock_1` centralizes the conditional `__fsetlocking` call.

## Control Flow
Each wrapper calls the corresponding libc open routine, then passes the returned `FILE *` to `unlock_1`. `unlock_std_streams` simply applies the helper to `stdin`, `stdout`, and `stderr`.

## Dependencies
Depends on `stdio.h`, optional `stdio_ext.h`, and libiberty declarations. Actual unlock behavior requires both `HAVE___FSETLOCKING` and `FSETLOCKING_BYCALLER`.

## Integration Points
This is a performance-oriented portability layer for code that is known to serialize its own stdio access and wants unlocked streams without littering call sites with platform checks.

## Risks
By-caller locking is only safe if the surrounding program really prevents concurrent access. On unsupported systems the wrappers silently degrade to normal locked streams.

## Test/Build Signals
The file has no local tests. Useful validation requires platform coverage that checks both the supported fast path and the no-op fallback.
