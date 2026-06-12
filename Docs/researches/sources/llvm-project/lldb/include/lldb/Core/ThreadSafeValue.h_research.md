# Research: sources/llvm-project/lldb/include/lldb/Core/ThreadSafeValue.h

## Purpose
Defines a template wrapper for protecting a single value with a recursive mutex.

## Important APIs/Data Structures
`ThreadSafeValue<T>` stores `T m_value` and `std::recursive_mutex m_mutex`. It exposes locked `GetValue` and `SetValue`, unlocked `GetValueNoLock` and `SetValueNoLock`, and `GetMutex` for callers that need to perform larger critical sections.

## Control Flow
Simple reads and writes lock internally. More complex users can lock `GetMutex()` and then use the no-lock accessors to avoid repeated locking while maintaining consistency.

## Dependencies
Depends only on the C++ mutex library and copy/move behavior of `T`.

## Integration Points
Can be embedded in debugger state objects where scalar or small aggregate state is shared between threads.

## Risks
Returning a const reference through `GetValueNoLock` is only safe while the caller owns the mutex. Recursive mutex use may hide lock-ordering issues.

## Test/Build Signals
Template instantiation and basic multi-threaded read/write tests are the main build and runtime signals.
