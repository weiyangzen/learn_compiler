# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_token.cc

## Purpose
Checks `std::stop_token` state queries and how tokens reflect their associated stop state. The source comments highlight: `create stop_source`; `create stop_token from stop_source`.

## Important APIs/data structures
Core standard types include `std::stop_source`, `std::stop_token`, `std::move`, `std::stop_callback`. Key member operations exercised are `get_token()`, `stop_possible()`, `stop_requested()`, `request_stop()`, `swap()`.

## Control flow
`main` drives `test01`, `test02`, `test03`. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, `libatomic` when the stop-token or semaphore implementation needs it, C++20 cooperative cancellation support.

## Integration points
Integration points include shared stop-state coordination across `stop_source`, `stop_token`, and `stop_callback`.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-add-options libatomic }; // { dg-do run { target c++20 } }. `VERIFY` assertions: 73.
