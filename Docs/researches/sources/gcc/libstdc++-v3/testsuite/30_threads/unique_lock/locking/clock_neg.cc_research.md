# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/unique_lock/locking/clock_neg.cc

## Purpose
Exercises `std::unique_lock` locking APIs, including timed-lock wrappers and invalid clock constraints. The source comments highlight: `no clok::rep or clok::period defined`; `cloc::time_point::duration should be the same as cloc::duration:`.

## Important APIs/data structures
Core standard types include `std::chrono::milliseconds`, `std::chrono::time_point<clok>`, `std::timed_mutex`, `std::unique_lock<std::timed_mutex>`, `std::defer_lock`, `std::chrono::time_point<cloc`, `std::chrono::seconds>`, `std::recursive_timed_mutex`, `std::unique_lock<std::recursive_timed_mutex>`. Key member operations exercised are `try_lock_until()`. Local helper data structures include `clok`, `cloc`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics.

## Dependencies
Dependencies include the mutex implementation under test.

## Integration points
Integration points include clock and timeout behavior that depends on scheduler timing.

## Risks
Primary risks are negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++20 } }; (void) l.try_lock_until(clok::now()); // { dg-error "here" }; (void) l.try_lock_until(cloc::now()); // { dg-error "here" }; // { dg-error "static assertion failed" "" { target *-*-* } 0 }. Expected compile diagnostics: 3 `dg-error` markers.
