# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/timed_mutex/dest/destructor_locked.cc

## Purpose
Exercises `std::timed_mutex` construction, basic locking, timed waits, native handles, and defect regressions. The source comments highlight: `Destroying locked mutex raises system error, or undefined.`; `POSIX == may fail with EBUSY.`.

## Important APIs/data structures
Core standard types include `std::timed_mutex`, `std::system_error`. Key member operations exercised are `lock()`.

## Control flow
`main` performs the check directly in a single linear scenario. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, the mutex implementation under test, `std::system_error` and `std::errc` diagnostics.

## Integration points
Integration points include library-to-platform error mapping through `std::system_error`.

## Risks
Primary risks are the tested scenario relies on undefined or implementation-defined destruction of a locked mutex.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target c++11 }; // { dg-require-gthreads "" }. `VERIFY` assertions: 1.
