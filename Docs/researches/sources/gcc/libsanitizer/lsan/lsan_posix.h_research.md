# Research: sources/gcc/libsanitizer/lsan/lsan_posix.h

## Purpose
This header declares the POSIX-specific `ThreadContext` extension used by standalone LSan. It adds TLS and dynamic-TLS fields on top of the common thread base and declares the POSIX `ThreadStart` helper.

## Important APIs/data structures
- `ThreadContext final` extends `ThreadContextLsanBase`.
- Accessors `tls_begin()`, `tls_end()`, and `dtls()` expose the extra root-set ranges used during scanning.
- `ThreadStart(u32 tid, ThreadID os_id, ThreadType thread_type)` is the POSIX thread-start entry point.

## Control flow
The header itself has no logic, but it establishes that POSIX thread startup is a two-step process: construct the concrete context, then populate stack/TLS/cache data in `OnStarted` before leak scanning can query it.

## Dependencies
It includes `lsan_thread.h` and `sanitizer_platform.h` and forward-declares sanitizer-common `DTLS`.

## Integration points
`lsan_thread.cpp` allocates this concrete `ThreadContext`, `lsan_posix.cpp` defines its methods, and `lsan_common.cpp` eventually reads the stored TLS/DTLS bounds through `GetThreadRangesLocked`.

## Risks
The header is small but tightly coupled to `lsan_posix.cpp`; if new thread-root fields are added in one file but not the other, leak scanning will silently degrade. The hard `#error` off non-POSIX platforms prevents accidental misuse but raises portability friction.

## Test/build signals
It is build-gated by `SANITIZER_POSIX`. Successful compilation implies the platform expects POSIX-style thread lifecycle interception rather than Fuchsia hook-based startup.
