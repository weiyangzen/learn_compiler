# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/stop_token/stop_callback/destructible_neg.cc

## Purpose
Tests `std::stop_callback` registration, invocation, destruction, and negative constraints around callback types.

## Important APIs/data structures
Core standard types include `std::stop_token`, `std::stop_callback<F`, `std::stop_callback<F>`, `std::stop_callback<G`, `std::stop_callback<G>`. Local helper data structures include `F`, `G`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics.

## Dependencies
Dependencies include C++20 cooperative cancellation support.

## Integration points
Integration points include the DejaGnu testsuite harness and the standard library implementation under test.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection, callback deregistration and recursive stop-state access are prone to deadlocks and use-after-free bugs.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++20 } }; auto bad = sizeof(std::stop_callback<F>); // { dg-error "here" }; auto bad = sizeof(std::stop_callback<G>); // { dg-error "here" }; // { dg-error "static assertion failed" "" { target *-*-* } 0 }; // { dg-error "private within this context" "" { target *-*-* } 0 }. Expected compile diagnostics: 4 `dg-error` markers.
