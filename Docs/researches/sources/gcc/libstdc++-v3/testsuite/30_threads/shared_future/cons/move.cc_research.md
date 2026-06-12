# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/shared_future/cons/move.cc

## Purpose
Checks `std::shared_future` construction and assignment semantics, with emphasis on shared state propagation. The source comments highlight: `construct from rvalue future`.

## Important APIs/data structures
Core standard types include `std::promise<int>`, `std::future<int>`, `std::shared_future<int>`, `std::move`.

## Control flow
`main` drives `test01`.

## Dependencies
Dependencies include POSIX thread support via `-pthread`, the configured gthreads backend, shared-state support from `<future>`.

## Integration points
Integration points include future shared-state handoff between producers and multiple consumers.

## Risks
Primary risks are .

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-do run }; // { dg-additional-options "-pthread" { target pthread } }; // { dg-require-effective-target c++11 }; // { dg-require-gthreads "" }.
