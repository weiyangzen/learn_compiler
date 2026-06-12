# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/timed_mutex/native_handle/typesizes.cc

## Purpose
Exercises `std::timed_mutex` construction, basic locking, timed waits, native handles, and defect regressions.

## Important APIs/data structures
Core standard types include `std::timed_mutex`.

## Control flow
`main` performs the check directly in a single linear scenario.

## Dependencies
Dependencies include POSIX thread support via `-pthread`, the configured gthreads backend, the mutex implementation under test.

## Integration points
Integration points include the implementation's native thread or mutex handle types.

## Risks
Primary risks are ABI and native-handle assumptions are implementation-specific and can break on new ports.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target c++11 }; // { dg-require-gthreads-timed "" }.
