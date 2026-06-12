# Research: sources/llvm-project/libcxx/test/support/make_test_thread.h

## Purpose
Abstracts thread creation for tests so vendors can adapt thread setup on platforms where raw `std::thread` construction is insufficient.

## Important APIs/Data Structures
The `support` namespace provides `make_test_thread` and, in C++20 and later, `make_test_jthread`.

## Control Flow
Both helpers perfectly forward a callable and its arguments into the corresponding standard thread constructor.

## Dependencies
Depends on `<thread>`, `<utility>`, and `test_macros.h`.

## Integration Points
Concurrency tests should use these helpers when thread creation is incidental to the feature under test rather than the feature being tested.

## Risks
Downstream vendor changes may alter thread attributes or creation behavior. Tests that specifically validate standard thread constructors should not route through this abstraction.

## Test/Build Signals
Compilation depends on thread support and language mode; runtime success is provided by the consuming concurrency tests.
