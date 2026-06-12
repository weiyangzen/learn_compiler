# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/semaphore/try_acquire_until.cc

## Purpose
Exercises the C++20 semaphore API surface, its constraints, and regression-sensitive acquire/release timing behavior. The source comments highlight: `Set the base time T0 first, so that even if there's a delay before the`; `deadline AT is computed, it won't shrink the measured DIFF to the point`.

## Important APIs/data structures
Core standard types include `std::chrono_literals`, `std::counting_semaphore<10>`, `std::chrono::system_clock::now`, `std::chrono::steady_clock::now`, `std::binary_semaphore`, `std::atomic<int>`, `std::thread`, `std::chrono::nanoseconds`, `std::chrono::time_point<Clock>`, `std::chrono`. Key member operations exercised are `acquire()`, `try_acquire_until()`, `wait()`, `notify_one()`, `detach()`, `release()`.

## Control flow
`main` drives `test01`, `test02`, `test_absolute`. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, `libatomic` when the stop-token or semaphore implementation needs it, `<chrono>` clocks and durations, the standard threading runtime, C++20 semaphore support.

## Integration points
Integration points include clock and timeout behavior that depends on scheduler timing, real thread creation, joining, and OS scheduling, semaphore waits and releases against libstdc++'s synchronization backend.

## Risks
Primary risks are timing-sensitive checks can become flaky on slow or heavily loaded systems.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run { target c++20 } }; // { dg-require-gthreads "" }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-add-options libatomic }. `VERIFY` assertions: 8.
