# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/shared_timed_mutex/try_lock_until/clock_neg.cc

## Purpose
Exercises `std::shared_timed_mutex` construction and timed shared/exclusive locking semantics, including regression cases. The source comments highlight: `no clok::rep or clok::period defined`; `cloc::time_point::duration should be the same as cloc::duration:`.

## Important APIs/data structures
Core standard types include `std::chrono::milliseconds`, `std::chrono::time_point<clok>`, `std::shared_timed_mutex`, `std::chrono::time_point<cloc`, `std::chrono::seconds>`. Key member operations exercised are `try_lock_until()`, `try_lock_shared_until()`. Local helper data structures include `clok`, `cloc`.

## Control flow
The file is intentionally compile-negative: the annotated declarations or expressions must be rejected with the expected diagnostics.

## Dependencies
Dependencies include the mutex implementation under test.

## Integration points
Integration points include clock and timeout behavior that depends on scheduler timing.

## Risks
Primary risks are timing-sensitive checks can become flaky on slow or heavily loaded systems, negative tests depend on diagnostics or assertion-enabled builds remaining stable enough for the expected rejection.

## Test/build signals
Test mode: compile-only. DejaGnu directives: // { dg-do compile { target c++20 } }; (void) m.try_lock_until(clok::now()); // { dg-error "here" }; (void) m.try_lock_shared_until(cloc::now()); // { dg-error "here" }; // { dg-error "static assertion failed" "" { target *-*-* } 0 }. Expected compile diagnostics: 3 `dg-error` markers.
