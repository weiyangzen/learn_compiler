# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_posix.h

## Purpose
Declares the POSIX-specific standalone LSan thread context. It stores stack, TLS, allocator-cache, and dynamic TLS metadata for each registered thread.

## Important APIs/Data Structures
The key data structure is `class ThreadContext final : public ThreadContextLsanBase`, with fields and accessors for `stack_begin_`, `stack_end_`, `tls_begin_`, `tls_end_`, `cache_begin_`, `cache_end_`, and `DTLS *dtls_`. It also declares `ThreadStart`.

## Control Flow
Control flow is defined by `OnStarted`: POSIX startup code fills an argument record with captured ranges, then the context stores them before common scanning reads the accessors under lock.

## Dependencies
Depends on `lsan_thread.h` and the sanitizer `DTLS` forward declaration. It is the header counterpart to `lsan_posix.cpp`.

## Integration Points
Integrates with `GetThreadRangesLocked` in `lsan_posix.cpp` and `ProcessThread` in `lsan_common.cpp`, which excludes allocator cache ranges from TLS and scans dynamic TLS when available.

## Risks
Risks include stale or uninitialized ranges and ABI drift with the `OnStartedArgs` layout in the implementation. Because common scanning trusts these accessors, incorrect bounds can produce both false leaks and unsafe memory reads.

## Test/Build Signals
Build signals are POSIX-only source inclusion and successful override of the base thread context. Tests should validate captured ranges for main, worker, detached, and exiting threads.

