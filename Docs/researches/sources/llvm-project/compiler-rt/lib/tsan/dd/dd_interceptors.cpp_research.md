# Research: sources/llvm-project/compiler-rt/lib/tsan/dd/dd_interceptors.cpp

## Purpose
Implements pthread and condition-variable interceptors for the experimental deadlock detector.

## Important APIs/Data Structures
Important state includes TLS `thr`, TLS `initing`, global `inited`, data segment bounds, `InitThread`, `init_cond`, exported `__dsan_*` hooks, and `InitializeInterceptors`.

## Control Flow
Interceptors lazily initialize runtime/thread state, call deadlock detector hooks before and after mutex/rwlock/spinlock operations, wrap condition variables with separately allocated real condvars, and pass through symbolizer-related IO calls. Initialization registers interceptors and guesses data segment bounds.

## Dependencies
Depends on pthreads, interception library, sanitizer internal allocator, glibc version handling, proc maps, and `dd_rtl.h`.

## Integration Points
Connects libc synchronization APIs and manual `__dsan_*` annotations to the detector core in `dd_rtl.cpp`.

## Risks
Condition variable substitution relies on storing an allocated pointer in user condvar storage. Lazy initialization must avoid recursion via `initing`. Data-segment guessing is acknowledged as unreliable.

## Test/Build Signals
Build signal is DD runtime compilation. Runtime signal is successful interception of pthread lock APIs and printed lock-order-inversion reports when cycles are found.
