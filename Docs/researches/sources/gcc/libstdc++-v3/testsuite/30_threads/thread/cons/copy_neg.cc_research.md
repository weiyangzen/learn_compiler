# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/thread/cons/copy_neg.cc

## Purpose
Exercises `std::thread` constructor and move semantics, including negative cases and regression coverage.

## Important APIs/data structures
Core standard types include `std::thread`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics. Threaded cases create worker threads or callbacks, synchronize through joins or shared state, and then assert the final observable behavior.

## Dependencies
Dependencies include the configured gthreads backend, the standard threading runtime.

## Integration points
Integration points include real thread creation, joining, and OS scheduling.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++11 } }; // { dg-require-gthreads "" }; test_type t2(t1); // { dg-error "deleted" }; // { dg-prune-output "include" }. Expected compile diagnostics: 1 `dg-error` markers.
