# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/thread/members/hardware_concurrency.cc

## Purpose
Validates core `std::thread` member functions such as `join`, `detach`, `joinable`, and `hardware_concurrency`.

## Important APIs/data structures
Core standard types include `std::thread::hardware_concurrency`.

## Control flow
`main` performs the check directly in a single linear scenario. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, the standard threading runtime.

## Integration points
Integration points include real thread creation, joining, and OS scheduling.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target c++11 }; // { dg-require-gthreads "" }; // { dg-require-nprocs "" }. `VERIFY` assertions: 1.
