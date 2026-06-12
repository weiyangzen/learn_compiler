# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_deadlock_detector_interface.h

## Purpose
This header defines the abstract deadlock detector interface shared by sanitizer deadlock detector implementations.

## Important APIs/data structures
`DDMutex` stores implementation-specific mutex metadata plus user mutex context. Version 1 uses an `uptr id` and creation stack; version 2 uses a `u32 id`, recursion count, and atomic owner. `DDFlags` carries `second_deadlock_stack`. `DDReport` describes a lock cycle with thread context, mutex contexts, and two stack ids per edge. `DDCallback` supplies physical and logical thread pointers plus virtual `Unwind` and `UniqueTid`. `DDetector` is the virtual detector interface and factory.

## Control flow
The interface itself supplies mostly no-op virtual defaults. Implementations override thread creation/destruction, mutex lifecycle, lock/unlock hooks, and `GetReport`. Instrumentation calls hooks around mutex operations and later asks for a pending report.

## Dependencies
It depends on `sanitizer_internal_defs.h` and `sanitizer_atomic.h`. `SANITIZER_DEADLOCK_DETECTOR_VERSION` defaults to 1 unless defined by the build.

## Integration points
Both `sanitizer_deadlock_detector1.cpp` and `sanitizer_deadlock_detector2.cpp` implement this interface. Sanitizer runtimes use it as the stable boundary between lock instrumentation and detector internals.

## Risks
Changing `DDMutex` layout is version-conditional and affects instrumented runtime storage. The default no-op virtual methods make it possible to run without detection but can hide missing implementation selection. `DDReport` has a fixed maximum loop size.

## Test/build signals
Signals include compilation with detector version 1 and 2, ABI/layout checks for `DDMutex`, tests that callbacks provide unwind and thread ids, and diagnostics that consume `DDReport`.
