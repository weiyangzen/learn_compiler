# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/semaphore/least_max_value_neg.cc

## Purpose
Exercises the C++20 semaphore API surface, its constraints, and regression-sensitive acquire/release timing behavior.

## Important APIs/data structures
Core standard types include `std::counting_semaphore<`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics.

## Dependencies
Dependencies include the configured gthreads backend, C++20 semaphore support.

## Integration points
Integration points include semaphore waits and releases against libstdc++'s synchronization backend, the hosted-library configuration expected by the testsuite.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++20 } }; // { dg-require-effective-target gthreads { target { ! *-*-linux* } } }; // { dg-require-effective-target hosted }; // { dg-error "static assertion failed" "" { target *-*-* } 0 }. Expected compile diagnostics: 1 `dg-error` markers.
