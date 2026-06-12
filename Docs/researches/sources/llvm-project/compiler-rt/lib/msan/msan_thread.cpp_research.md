# Research: sources/llvm-project/compiler-rt/lib/msan/msan_thread.cpp

## Purpose
Implements MSan thread object lifecycle, stack/TLS discovery and unpoisoning, thread-local allocator cache setup, dynamic TLS cleanup, and fiber stack switching support.

## Important APIs/Data Structures
Implements `MsanThread::Create`, `SetThreadStackAndTls`, `ClearShadowForThreadStackAndTLS`, `Init`, `TSDDtor`, `Destroy`, `ThreadStart`, stack accessors, `AddrIsInStack`, `StartSwitchFiber`, and `FinishSwitchFiber`. Uses `StackBounds` for current and next fiber stacks.

## Control Flow
`Create` mmaps a zeroed thread object and records callback/argument/destructor iterations. `Init` discovers stack/TLS, validates stack mapping, clears shadow for stack/TLS/dynamic TLS, and initializes malloc storage. `Destroy` commits allocator cache, clears stack/TLS shadow again for later TSD destructors, unmaps the object, and destroys dynamic TLS metadata. Fiber switching records the next stack during start and commits it during finish while optionally returning old stack bounds.

## Dependencies
Depends on `msan.h`, interface unpoisoning functions, sanitizer stack/TLS and dynamic TLS helpers, and `msan_allocator.h`.

## Integration Points
Pthread interceptor creates `MsanThread` objects and starts them through `MsanThreadStartFunc`. Platform TSD code calls `MsanThread::TSDDtor`. Allocator uses the thread's malloc storage. Unwinding and fiber APIs use stack bounds.

## Risks
The object has no constructor and must be valid when mmap-zeroed. Stack/TLS shadow must be cleared both at init and teardown to prevent false positives in runtime/TSD code. Fiber switching has checks that forbid nested switches and assumes caller-provided bounds are correct.

## Test/Build Signals
Threaded MSan tests, TLS tests, destructor-order tests, and fiber switching tests validate behavior. Runtime checks verify stack addresses are in application memory.
