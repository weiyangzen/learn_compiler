# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_source.cc

## Purpose
Exercises `std::stop_source` state propagation, comparison, swap, assignment, and stop-request behavior. The source comments highlight: `stop_source(nostopstate_t) constructor is explicit:`.

## Important APIs/data structures
Core standard types include `std::stop_source`, `std::move`, `std::is_convertible_v<std::nostopstate_t`, `std::stop_source>`, `std::nostopstate`. Key member operations exercised are `stop_possible()`, `stop_requested()`, `request_stop()`, `swap()`.

## Control flow
`main` drives `test01`, `test02`, `test03`. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions. Compile-time branches use `static_assert` to validate type traits, feature macros, or API availability without executing code.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, `libatomic` when the stop-token or semaphore implementation needs it, C++20 cooperative cancellation support.

## Integration points
Integration points include shared stop-state coordination across `stop_source`, `stop_token`, and `stop_callback`.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-add-options libatomic }; // { dg-do run { target c++20 } }. `VERIFY` assertions: 64. `static_assert` checks: 1.
