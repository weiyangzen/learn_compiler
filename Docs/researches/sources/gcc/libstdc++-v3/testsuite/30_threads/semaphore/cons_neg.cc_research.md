# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/semaphore/cons_neg.cc

## Purpose
Exercises the C++20 semaphore API surface, its constraints, and regression-sensitive acquire/release timing behavior. The source comments highlight: `Preconditions: desired >= 0 is true, and desired <= max() is true.`.

## Important APIs/data structures
Core standard types include `std::binary_semaphore`.

## Control flow
`main` performs the check directly in a single linear scenario.

## Dependencies
Dependencies include `libatomic` when the stop-token or semaphore implementation needs it, C++20 semaphore support.

## Integration points
Integration points include semaphore waits and releases against libstdc++'s synchronization backend, the hosted-library configuration expected by the testsuite.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: runtime. DejaGnu directives: // { dg-options "-D_GLIBCXX_ASSERTIONS" }; // { dg-do run { target c++20 xfail *-*-* } }; // { dg-require-effective-target hosted }; // { dg-add-options libatomic }.
