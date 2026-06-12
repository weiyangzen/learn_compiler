# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/semaphore/cons.cc

## Purpose
Exercises the C++20 semaphore API surface, its constraints, and regression-sensitive acquire/release timing behavior. The source comments highlight: `PR 110854 Constructor of std::counting_semaphore is not constexpr`.

## Important APIs/data structures
Core standard types include `std::counting_semaphore`, `std::binary_semaphore`, `std::counting_semaphore<5>`.

## Control flow
There is no runtime path; the translation unit succeeds only if the top-level declarations, `static_assert`s, and template uses compile cleanly.

## Dependencies
Dependencies include the configured gthreads backend, C++20 semaphore support.

## Integration points
Integration points include semaphore waits and releases against libstdc++'s synchronization backend, the hosted-library configuration expected by the testsuite.

## Risks
Primary risks are .

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++20 } }; // { dg-require-effective-target gthreads { target { ! *-*-linux* } } }; // { dg-require-effective-target hosted }. Named regression notes: `PR 110854 Constructor of std::counting_semaphore is not constexpr`.
