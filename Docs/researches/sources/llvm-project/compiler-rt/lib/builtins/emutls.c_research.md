# Research: sources/llvm-project/compiler-rt/lib/builtins/emutls.c

## Purpose
Implements emulated thread-local storage for targets or modes where native TLS is unavailable, centered on `__emutls_get_address`.

## Important APIs/Data Structures
Defines `emutls_address_array`, per-variable control objects, pthread or Windows TLS keys, allocation helpers, and synchronization primitives. It manages per-thread arrays of allocated TLS blocks with alignment support.

## Control Flow
Initialization creates a per-process TLS key once. `__emutls_get_address` obtains the thread array, assigns a variable index under lock if needed, grows the per-thread array, allocates/copies the variable initial image, and returns the thread-specific address. Destructors free per-thread allocations, with Android delaying cleanup rounds.

## Dependencies
Depends on `stdint.h`, `stdlib.h`, `string.h`, `int_lib.h`, and either pthread APIs or Windows TLS/critical-section APIs.

## Integration Points
Integrated with compiler-generated references to emulated TLS control objects and with libc++/C++ destructor behavior on platforms lacking native TLS support.

## Risks
Concurrency and destructor ordering are high risk. Index assignment must be atomic enough across threads, alignment bookkeeping must preserve the original allocation pointer, and Android destructor rounds must not race thread_local destructor fallbacks.

## Test/Build Signals
Build both POSIX and Windows branches. Runtime tests should access multiple emutls variables from many threads, verify initializers and alignment, and check cleanup under thread exit/destructor scenarios.
