# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/shared_timed_mutex/cons/copy_neg.cc

## Purpose
Exercises `std::shared_timed_mutex` construction and timed shared/exclusive locking semantics, including regression cases.

## Important APIs/data structures
Core standard types include `std::shared_timed_mutex`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics.

## Dependencies
Dependencies include the configured gthreads backend, the mutex implementation under test.

## Integration points
Integration points include the DejaGnu testsuite harness and the standard library implementation under test.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++14 } }; // { dg-require-gthreads "" }; mutex_type m2(m1); // { dg-error "deleted" }; // { dg-prune-output "include" }. Expected compile diagnostics: 1 `dg-error` markers.
