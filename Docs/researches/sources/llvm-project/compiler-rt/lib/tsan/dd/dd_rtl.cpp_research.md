# Research: sources/llvm-project/compiler-rt/lib/tsan/dd/dd_rtl.cpp

## Purpose
Implements the deadlock detector runtime core: context initialization, stack capture, report printing, and mutex event forwarding.

## Important APIs/Data Structures
Key APIs are `Initialize`, `ThreadInit`, `ThreadDestroy`, `MutexBeforeLock`, `MutexAfterLock`, `MutexBeforeUnlock`, and `MutexDestroy`; key structures come from `Context`, `Thread`, and `Callback`.

## Control Flow
Initialization constructs global context in static storage, initializes interceptors and flags, and creates a sanitizer_common `DDetector`. Thread init creates detector physical/logical threads. Mutex events look up or create mutex records, notify the detector, and print any returned cycle report.

## Dependencies
Depends on sanitizer common flags, flag parser, stacktrace, stack depot, placement new, and deadlock detector interfaces.

## Integration Points
This is called by `dd_interceptors.cpp` for real pthread events and by exported DSAN annotation hooks.

## Risks
Report generation suppresses interceptor recursion by toggling `ignore_interceptors`. Missing mutex records on destroy are ignored. Stack skip values are tuned to current call depth.

## Test/Build Signals
Runtime signal is a formatted `lock-order-inversion` warning with stack traces; build signal is linkage with sanitizer_common deadlock detector implementation.
