# Research: sources/llvm-project/compiler-rt/lib/tsan/dd/dd_rtl.h

## Purpose
Declares the experimental deadlock detector runtime data structures and entry points.

## Important APIs/Data Structures
Important declarations are `Flags`, `UserMutex`, `Thread`, `Callback`, `MutexHashMap`, `Context`, `flags()`, and lifecycle/mutex event functions.

## Control Flow
This header has no runtime flow beyond returning a static flags object; it defines the contract implemented by `dd_rtl.cpp` and consumed by interceptors.

## Dependencies
Depends on sanitizer internal defs, deadlock detector interface, flags, internal allocator, address hash map, and mutex primitives.

## Integration Points
Provides the shared interface between DD interceptors and runtime core.

## Risks
The fixed `AddrHashMap<UserMutex, 31051>` capacity/hash behavior is part of runtime scaling. Header changes must stay aligned with implementation expectations.

## Test/Build Signals
Build signal is successful inclusion by both DD source files; runtime behavior is exercised through those implementations.
