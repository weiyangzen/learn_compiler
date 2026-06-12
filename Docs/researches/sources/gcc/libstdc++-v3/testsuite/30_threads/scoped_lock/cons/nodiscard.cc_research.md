# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/scoped_lock/cons/nodiscard.cc

## Purpose
Validates `std::scoped_lock` constructor behavior, including multi-lock acquisition, adopt-lock handling, and C++17 usability helpers.

## Important APIs/data structures
Local helper data structures include `Mutex`.

## Control flow
The file is structured around helper routines `test_nodiscard` that are used as the test entry points.

## Dependencies
Dependencies include POSIX thread support via `-pthread`, the configured gthreads backend, the mutex implementation under test.

## Integration points
Integration points include the DejaGnu testsuite harness and the standard library implementation under test.

## Risks
Primary risks are .

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++17 } }; // { dg-require-gthreads "" }; // { dg-additional-options "-pthread" { target pthread } }; scoped_lock{m}; // { dg-warning "ignoring return value" }; scoped_lock{adopt_lock, m}; // { dg-warning "ignoring return value" }; scoped_lock(adopt_lock, m); // { dg-warning "ignoring return value" }; scoped_lock(m, m2); // { dg-warning "ignoring return value" }; scoped_lock{m, m2}; // { dg-warning "ignoring return value" }; scoped_lock{adopt_lock, m, m2}; // { dg-warning "ignoring return value" }; scoped_lock(adopt_lock, m, m2); // { dg-warning "ignoring return value" }. Expected warnings: 7 `dg-warning` markers.
