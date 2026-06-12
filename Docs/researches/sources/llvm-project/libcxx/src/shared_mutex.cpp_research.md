# Research: sources/llvm-project/libcxx/src/shared_mutex.cpp

## Purpose
Defines out-of-line libc++ shared mutex behavior and ABI-stable `std::shared_timed_mutex` forwarding methods.

## Important APIs/Data Structures
The central type is `std::__shared_mutex_base`, with a state word containing `__write_entered_` and `__n_readers_` bits, plus mutex and condition-variable gates. Public methods cover exclusive and shared lock, try-lock, and unlock operations.

## Control Flow
Exclusive lock waits for no writer, marks writer entered, then waits for readers to drain. Shared lock waits while a writer is pending or reader count is saturated, then increments the count. Unlock paths clear or decrement state and notify the correct gate.

## Dependencies
Uses `<mutex>`, `<shared_mutex>`, and an optional ELF pthread link pragma.

## Integration Points
`shared_timed_mutex` delegates to `__base_`, preserving symbols used by the public `<shared_mutex>` API.

## Risks
Lost wakeups, reader-count saturation, fairness while a writer is waiting, and ABI stability of out-of-line methods are the main risks.

## Test/Build Signals
Signals include shared mutex conformance tests, reader/writer stress tests, try-lock behavior, saturation-adjacent cases, and pthread-linked builds.
