# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic/requirements/types_neg.cc

## Purpose
This testcase targets the primary `std::atomic` API surface or one of its specialization-sensitive requirements. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. The file expects a specific diagnostic, so failure means either the header is incorrectly accepted or the wrong error path is taken.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `std::atomic<const int>`, `std::atomic<volatile int>`, `std::atomic<const volatile int>`, `std::atomic<MoveOnly>`, `std::atomic<NoMove>`. Local helper types: `MoveOnly`, `NoMove`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. For negative coverage, control flow ends at the expected compiler diagnostic instead of a successful translation.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++20 }`, `dg-error "assignment to read-only type" "" { target *-*-* } 0`, `dg-error "static assertion failed" "" { target *-*-* } 0`, `dg-error "use of deleted function" "" { target *-*-* } 0`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior. Negative tests only cover the specific rejected form encoded here; nearby invalid forms can still go untested.

## Test/Build Signals
Directive summary: `dg-do compile { target c++20 }`, `dg-error "assignment to read-only type" "" { target *-*-* } 0`, `dg-error "static assertion failed" "" { target *-*-* } 0`, `dg-error "use of deleted function" "" { target *-*-* } 0`. Diagnostic signal: the testcase expects a specific compiler error rather than a successful translation. Build signal: success is determined without a standalone runtime entry point.
