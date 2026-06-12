# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_callback/destroy.cc

## Purpose
Tests `std::stop_callback` registration, invocation, destruction, and negative constraints around callback types. The source comments highlight: `PR libstdc++/92895`; `Callback function must not be destroyed while still executing.`.

## Important APIs/data structures
Core standard types include `std::atomic<int>`, `std::this_thread::sleep_for`, `std::chrono::milliseconds`, `std::stop_source`, `std::stop_token`, `std::thread`, `std::stop_callback<F>`. Key member operations exercised are `get_token()`, `request_stop()`, `join()`. Local helper data structures include `F`.

## Control flow
`main` drives `test01`. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, `libatomic` when the stop-token or semaphore implementation needs it, the standard threading runtime, C++20 cooperative cancellation support.

## Integration points
Integration points include clock and timeout behavior that depends on scheduler timing, real thread creation, joining, and OS scheduling, shared stop-state coordination across `stop_source`, `stop_token`, and `stop_callback`.

## Risks
Primary risks are callback deregistration and recursive stop-state access are prone to deadlocks and use-after-free bugs, the file is also a regression guard for issue identifiers `92895`.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-add-options libatomic }; // { dg-do run { target c++20 } }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-gthreads "" }. `VERIFY` assertions: 1. Named regression notes: `PR libstdc++/92895`.
