# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/shared_future/members/clock_neg.cc

## Purpose
Exercises `std::shared_future` observers and waiting APIs, including value access, readiness detection, and clock-related constraints. The source comments highlight: `no clok::rep or clok::period defined`; `cloc::time_point::duration should be the same as cloc::duration:`.

## Important APIs/data structures
Core standard types include `std::chrono::milliseconds`, `std::chrono::time_point<clok>`, `std::promise<void>`, `std::shared_future<void>`, `std::chrono::time_point<cloc`, `std::chrono::seconds>`. Key member operations exercised are `wait_until()`. Local helper data structures include `clok`, `cloc`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics.

## Dependencies
Dependencies include shared-state support from `<future>`.

## Integration points
Integration points include clock and timeout behavior that depends on scheduler timing, future shared-state handoff between producers and multiple consumers.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++20 } }; f.wait_until(clok::now()); // { dg-error "here" }; f.wait_until(cloc::now()); // { dg-error "here" }; // { dg-error "static assertion failed" "" { target *-*-* } 0 }. Expected compile diagnostics: 3 `dg-error` markers.
