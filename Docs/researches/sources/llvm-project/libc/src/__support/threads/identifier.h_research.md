# Research: sources/llvm-project/libc/src/__support/threads/identifier.h

## Purpose
Provides internal thread ID lookup and optional cache manipulation.

## Important APIs/Data Structures
Functions are `get_tid_cache()`, `gettid()`, and `force_set_tid(pid_t)`. In full builds, the cache points at `self.attrib->tid`; otherwise no cache is used.

## Control Flow
`gettid()` returns the cached TID when available and positive. Otherwise it calls the `SYS_gettid` syscall. `force_set_tid()` writes the cache only when libc owns thread state.

## Dependencies
Depends on `thread.h` in full builds, `pid_t`, syscall support, optimization macros, and `<sys/syscall.h>`.

## Integration Points
Used by Unix mutex and rwlock wrappers to detect ownership and deadlock conditions.

## Risks
The cache relies on libc-controlled thread state and can be invalid across fork unless updated. Non-full builds intentionally avoid caching because libc does not own the fork routine.

## Test/Build Signals
Tests should compare cached and syscall TIDs in full builds, validate `force_set_tid()` for fork handling, and ensure non-full builds still retrieve valid syscall TIDs.
