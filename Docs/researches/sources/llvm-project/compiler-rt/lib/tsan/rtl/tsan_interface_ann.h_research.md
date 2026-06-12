# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface_ann.h

## Purpose
This small public header declares the minimal dynamic annotation synchronization primitives `__tsan_acquire` and `__tsan_release`. It is meant for inclusion by instrumented code or tests without pulling in the broader runtime interface.

## Important APIs/Data Structures
The only declared APIs are `SANITIZER_INTERFACE_ATTRIBUTE void __tsan_acquire(void *addr)` and `SANITIZER_INTERFACE_ATTRIBUTE void __tsan_release(void *addr)`. There are no data structures besides include guards and C linkage guards.

## Control Flow
The header has no executable control flow. It establishes C ABI linkage when included from C++ and relies on implementation in `tsan_interface.cpp`, where the functions call `Acquire` and `Release` on the current thread with the caller PC.

## Dependencies
It includes `sanitizer_common/sanitizer_internal_defs.h` for visibility/export attributes. It intentionally avoids depending on TSan runtime internals.

## Integration Points
The header is included by `tsan_interface.cpp` and may be included by clients that only need manual happens-before edges. Apple interceptors also use these annotation functions for queue-like APIs such as OSAtomic queues and XPC wrappers.

## Risks
Because the header exposes raw synchronization annotations, incorrect client pairing can hide real races or create misleading ordering. Changing names or attributes would break external code using the stable annotation ABI.

## Test/Build Signals
Build signals include C and C++ inclusion without extra dependencies and exported symbols resolving at link time. Runtime tests should verify that `__tsan_release(addr)` followed by `__tsan_acquire(addr)` suppresses expected race reports only when used in a true synchronization pattern.
