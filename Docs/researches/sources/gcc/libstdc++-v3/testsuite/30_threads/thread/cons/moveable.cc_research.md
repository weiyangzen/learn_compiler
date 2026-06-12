# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/thread/cons/moveable.cc

## Purpose
Exercises `std::thread` constructor and move semantics, including negative cases and regression coverage. The source comments highlight: `copy move construct`; `copied new thread old id, original thread default id`.

## Important APIs/data structures
Core standard types include `std::thread`, `std::move`, `std::thread::id`. Key member operations exercised are `joinable()`, `join()`. Local helper data structures include `moveable`.

## Control flow
The file is structured around helper routines `test01` that are used as the test entry points. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior. Each scenario ends in `VERIFY` assertions that lock in both success paths and error conditions.

## Dependencies
Dependencies include libstdc++ testsuite hooks such as `VERIFY`, POSIX thread support via `-pthread`, the configured gthreads backend, the standard threading runtime.

## Integration points
Integration points include real thread creation, joining, and OS scheduling.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target c++11 }; // { dg-require-gthreads "" }. `VERIFY` assertions: 12.
