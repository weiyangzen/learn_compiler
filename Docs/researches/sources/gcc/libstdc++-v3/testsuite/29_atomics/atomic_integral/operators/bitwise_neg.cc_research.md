# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic_integral/operators/bitwise_neg.cc

## Purpose
This testcase targets integral atomic specializations, especially constructor forms, operator support, or non-member overloads. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. The file expects a specific diagnostic, so failure means either the header is incorrectly accepted or the wrong error path is taken.

## Important APIs/Data Structures
Headers under test: `<atomic>`, `<testsuite_common_types.h>`. Testsuite meta-programming helpers from `testsuite_common_types.h` drive the same check across multiple built-in or user-defined types.

## Control Flow
`main` contains the full scenario setup and assertion path directly in the translation unit. For negative coverage, control flow ends at the expected compiler diagnostic instead of a successful translation.

## Dependencies
Included headers: `<atomic>`, `<testsuite_common_types.h>`. DejaGNU directives: `dg-do compile { target c++11 }`, `dg-error "operator" "" { target *-*-* } 499`, `dg-error "operator" "" { target *-*-* } 500`, `dg-error "operator" "" { target *-*-* } 501`, `dg-prune-output "declared here"`. `testsuite_common_types.h` provides reusable typelists and predicate functors for sweeping the same operation across multiple integral types.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior. Negative tests only cover the specific rejected form encoded here; nearby invalid forms can still go untested.

## Test/Build Signals
Directive summary: `dg-do compile { target c++11 }`, `dg-error "operator" "" { target *-*-* } 499`, `dg-error "operator" "" { target *-*-* } 500`, `dg-error "operator" "" { target *-*-* } 501`, `dg-prune-output "declared here"`. Diagnostic signal: the testcase expects a specific compiler error rather than a successful translation. Execution signal: the translation unit defines `main`, so DejaGNU can build and run it directly when the mode is `dg-do run`.
