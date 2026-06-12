# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_source/assign.cc

## Purpose
Exercises `std::stop_source` state propagation, comparison, swap, assignment, and stop-request behavior.

## Important APIs/data structures
Core standard types include `std::stop_source`, `std::nostopstate`, `std::move`.

## Control flow
`main` drives `test01`, `test02`. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, `libatomic` when the stop-token or semaphore implementation needs it, C++20 cooperative cancellation support.

## Integration points
Integration points include the DejaGnu testsuite harness and the standard library implementation under test.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-add-options libatomic }; // { dg-do run { target c++20 } }. `VERIFY` assertions: 7.
