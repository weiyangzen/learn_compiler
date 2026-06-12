# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/semaphore/try_acquire.cc

## Purpose
Exercises the C++20 semaphore API surface, its constraints, and regression-sensitive acquire/release timing behavior.

## Important APIs/data structures
Core standard types include `std::counting_semaphore<10>`, `std::binary_semaphore`. Key member operations exercised are `acquire()`, `try_acquire()`, `release()`.

## Control flow
`main` drives `test01`, `test02`. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, `libatomic` when the stop-token or semaphore implementation needs it, C++20 semaphore support.

## Integration points
Integration points include semaphore waits and releases against libstdc++'s synchronization backend, the hosted-library configuration expected by the testsuite.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run { target c++20 } }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target gthreads { target { ! *-*-linux* } } }; // { dg-require-effective-target hosted }; // { dg-add-options libatomic }. `VERIFY` assertions: 6.
