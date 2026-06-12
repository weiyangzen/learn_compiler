# Research: sources/llvm-project/libcxx/test/support/Counter.h

## Purpose
Provides a small wrapper type that counts live instances, useful for tests that need to detect construction/destruction balance.

## Important APIs/Data Structures
`Counter_base` owns static `gConstructed`. `Counter<T>` wraps `T data_`, increments the counter on default/value/copy/move construction, decrements in the destructor, exposes `get()`, equality, ordering, assignment, and move operations in C++11+. It also specializes `std::hash<Counter<T>>`.

## Control Flow
Each constructor increments the global live count. Assignment only updates `data_`. Destructor decrements. Hashing delegates to `std::hash<T>` on the wrapped value.

## Dependencies
Depends on `<functional>` and `test_macros.h`.

## Integration Points
Used by libc++ tests that need a comparable/hashable type with visible lifetime accounting.

## Risks
The static counter is global per process, not per `T`, because it is inherited from `Counter_base`. Tests must reset/inspect it carefully and avoid assuming thread safety.

## Test/Build Signals
Header-only support file with include guards. Build signal is successful inclusion and correct counter changes in dependent tests.
