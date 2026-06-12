# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.wait/atomic_wait.pass.cpp

## Purpose
This C++20 test validates non-explicit `std::atomic_wait` for non-volatile and volatile atomics.

## Important APIs/Data Structures
It uses `std::atomic<T>`, `std::atomic_wait`, `std::atomic_notify_one`, `std::atomic_store`, `std::atomic_load`, `std::thread`, and `support::make_test_thread`.

## Control Flow
For each type, the test first calls `atomic_wait` with a value that does not match the current atomic value, proving it returns immediately. It then starts a thread that stores a new value and notifies; the main thread waits on the old value, wakes, checks the new value, and joins. The sequence is repeated for volatile atomics.

## Dependencies
Includes are `<atomic>`, `<type_traits>`, `<cassert>`, `<thread>`, `make_test_thread.h`, `test_macros.h`, and `atomic_helpers.h`. Unsupported modes are no threads and pre-C++20; `XFAIL` applies without 1024-bit atomics.

## Integration Points
It checks the free-function wait API as part of libc++'s atomics operations wait suite.

## Risks
Failures may manifest as deadlock, missed notification, incorrect immediate-return behavior, or missing volatile overloads.

## Test/Build Signals
No deadlock, successful assertions, and `noexcept` static checks signal success.
