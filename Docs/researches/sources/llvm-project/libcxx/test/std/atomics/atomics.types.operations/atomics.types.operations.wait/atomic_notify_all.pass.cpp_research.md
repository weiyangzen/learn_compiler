# Research: sources/llvm-project/libcxx/test/std/atomics/atomics.types.operations/atomics.types.operations.wait/atomic_notify_all.pass.cpp

## Purpose
This C++20 test verifies `std::atomic_notify_all` wakes all waiters for non-volatile and volatile atomics.

## Important APIs/Data Structures
It uses `std::atomic<T>`, `std::atomic_wait`, `std::atomic_notify_all`, `std::atomic_load`, `std::atomic_store`, `std::thread`, and `support::make_test_thread`. `is_ready[2]` coordinates when two waiter threads are blocked.

## Control Flow
For each atomic type, two worker threads confirm the initial value, mark themselves ready, wait while the atomic equals the old value, and later assert the new value. The main thread spins until both workers are ready, stores the new value, calls `atomic_notify_all`, and joins both threads. The full sequence is repeated for volatile atomics.

## Dependencies
Includes are `<atomic>`, `<type_traits>`, `<cassert>`, `<thread>`, `make_test_thread.h`, `test_macros.h`, and `atomic_helpers.h`. It is unsupported without threads or before C++20 and `XFAIL` without 1024-bit atomics.

## Integration Points
The file tests C++20 free-function wait/notify integration with libc++'s thread test support and atomic type matrix.

## Risks
Thread scheduling can expose flakiness if readiness ordering is wrong. Missing volatile overloads or notify-all only waking one waiter are key regressions.

## Test/Build Signals
Passing requires no deadlock, all assertions succeeding, and `noexcept` static checks.
