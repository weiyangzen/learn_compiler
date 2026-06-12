# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_callback/deadlock-mt.cc

## Purpose
Tests `std::stop_callback` registration, invocation, destruction, and negative constraints around callback types. The source comments highlight: `PR libstdc++/92895`; `Making a stop request runs the callbacks. Whichever of cb1 and cb2`.

## Important APIs/data structures
Core standard types include `std::stop_source`, `std::stop_token`, `std::unique_ptr<std::stop_callback<F>>`, `std::stop_callback`, `std::make_unique<std::stop_callback<F>>`. Key member operations exercised are `get_token()`, `reset()`, `request_stop()`.

## Control flow
`main` drives `test01`.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, `libatomic` when the stop-token or semaphore implementation needs it, C++20 cooperative cancellation support.

## Integration points
Integration points include shared stop-state coordination across `stop_source`, `stop_token`, and `stop_callback`.

## Risks
Primary risks are callback deregistration and recursive stop-state access are prone to deadlocks and use-after-free bugs, the file is also a regression guard for issue identifiers `92895`.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-add-options libatomic }; // { dg-do run { target c++20 } }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-gthreads "" }. Named regression notes: `PR libstdc++/92895`.
