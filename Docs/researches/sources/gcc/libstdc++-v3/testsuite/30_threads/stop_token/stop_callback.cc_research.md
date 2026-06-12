# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_callback.cc

## Purpose
Checks a focused libstdc++ threading testsuite contract for the file's API slice. The source comments highlight: `when callback is executed immediately, no change in ownership:`.

## Important APIs/data structures
Core standard types include `std::function<void`, `std::stop_source`, `std::stop_token`, `std::stop_callback`, `std::move`. Key member operations exercised are `request_stop()`, `get_token()`, `stop_possible()`.

## Control flow
`main` drives `test01`, `test02`, `test03`. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, `libatomic` when the stop-token or semaphore implementation needs it, C++20 cooperative cancellation support.

## Integration points
Integration points include shared stop-state coordination across `stop_source`, `stop_token`, and `stop_callback`.

## Risks
Primary risks are callback deregistration and recursive stop-state access are prone to deadlocks and use-after-free bugs.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-add-options libatomic }; // { dg-do run { target c++20 } }. `VERIFY` assertions: 30.
