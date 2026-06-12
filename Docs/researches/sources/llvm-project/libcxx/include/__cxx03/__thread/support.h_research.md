# Research: sources/llvm-project/libcxx/include/__cxx03/__thread/support.h

## Purpose
Selects and declares libc++ internal thread support types and functions for the active platform backend.

## Important APIs/Data Structures
Defines aliases such as `__libcpp_timespec_t`, mutex/recursive mutex/condvar/thread/thread-id/TLS/once types, and declares functions for mutex operations, condition variables, execute-once, thread creation/join/detach/id/yield/sleep, and TLS. The exact definitions come from included backend headers.

## Control Flow
Preprocessor configuration selects no-threads, external threading, C11 threads, pthreads, Windows, or other support headers. This top-level header exposes a uniform internal API so higher-level libc++ threading code does not call platform APIs directly.

## Dependencies
Includes `__config` and then conditionally includes support backend headers such as `support/pthread.h`, `support/c11.h`, or `support/external.h` depending on libc++ threading macros.

## Integration Points
This is the central abstraction layer under `thread`, mutexes, condition variables, futures, and thread id. Other headers depend on its type aliases and function names rather than platform APIs.

## Risks
Backend selection must match build configuration and linked runtime symbols. ABI and type-size mismatches between declarations and backend implementations can break all threading primitives. No-thread configurations must fail or stub consistently.

## Test/Build Signals
Full threading build matrix is the key signal: pthread, C11, external, Windows if applicable, and no-thread. Runtime tests should cover mutex/condvar/thread/TLS/once operations through higher-level standard APIs.
