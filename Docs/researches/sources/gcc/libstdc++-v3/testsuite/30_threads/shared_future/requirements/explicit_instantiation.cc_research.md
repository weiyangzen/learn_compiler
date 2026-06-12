# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/shared_future/requirements/explicit_instantiation.cc

## Purpose
Performs compile-time requirement checks for `std::shared_future`, including explicit instantiation and result-type constraints.

## Important APIs/data structures
Core standard types include `std::shared_future<int>`, `std::shared_future<int`, `std::shared_future<void>`, `std::shared_future<ClassType>`, `std::shared_future<ClassType`. Local helper data structures include `std`. The translation unit also checks explicit instantiation for `std::shared_future<int>`, `std::shared_future<int&>`, `std::shared_future<void>`, `std::shared_future<ClassType>`, `std::shared_future<ClassType&>`.

## Control flow
There is no runtime path; the translation unit succeeds only if the top-level declarations, `static_assert`s, and template uses compile cleanly.

## Dependencies
Dependencies include the configured gthreads backend, shared-state support from `<future>`.

## Integration points
Integration points include future shared-state handoff between producers and multiple consumers.

## Risks
Primary risks are .

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++11 } }; // { dg-require-gthreads "" }.
