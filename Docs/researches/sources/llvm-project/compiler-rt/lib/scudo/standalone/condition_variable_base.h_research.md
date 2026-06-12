# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/condition_variable_base.h

## Purpose
`condition_variable_base.h` defines the CRTP wrapper that gives Scudo condition variables a common interface while delegating actual waiting and notification to platform-specific derived classes.

## Important APIs/data structures
`ConditionVariableBase<Derived>` exposes `bindTestOnly`, `notifyAll(HybridMutex &)`, and `wait(HybridMutex &)`. In debug builds it stores `boundMutex` to verify that all operations use the same mutex.

## Control flow
The public methods optionally check the bound mutex, then call `Derived::notifyAllImpl` or `Derived::waitImpl`. This avoids virtual dispatch and keeps the allocator runtime small.

## Dependencies
It depends on `mutex.h` for `HybridMutex` and `thread_annotations.h` for lock annotations.

## Integration points
`ConditionVariableLinux` and `ConditionVariableDummy` are derived implementations. Any allocator subsystem using condition variables can use the base API independent of platform backend.

## Risks
Thread-safety annotations cannot fully express pointer aliasing, so debug binding is a runtime guard rather than a static guarantee. Incorrect derived implementations can violate the expected mutex-held contract.

## Test/build signals
Debug builds can catch wrong-mutex use through `CHECK_EQ`. Linux builds exercise futex behavior through the derived implementation; non-Linux builds exercise the dummy spin behavior if selected.
