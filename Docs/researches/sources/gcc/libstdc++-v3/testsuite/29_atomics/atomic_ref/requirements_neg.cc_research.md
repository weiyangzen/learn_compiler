# Research: sources/gcc/libstdc++-v3/testsuite/29_atomics/atomic_ref/requirements_neg.cc

## Purpose
This testcase targets `std::atomic_ref`, so it validates atomic operations on externally owned storage and the associated type/alignment rules. It is compile-only, so the expected signal is successful parsing, instantiation, overload resolution, or diagnostic emission rather than observed runtime values. The file expects a specific diagnostic, so failure means either the header is incorrectly accepted or the wrong error path is taken.

## Important APIs/Data Structures
Headers under test: `<atomic>`. Key library types/specializations: `std::atomic_ref<NonTrivial<0>`, `std::atomic_ref<const NonTrivial<1>`, `std::atomic_ref<volatile NonTrivial<2>`, `std::atomic_ref<const volatile NonTrivial<3>`, `std::atomic_ref<NonLockFree<0>`, `std::atomic_ref<const NonLockFree<1>`, `std::atomic_ref<volatile NonLockFree<2>`, `std::atomic_ref<const volatile NonLockFree<3>`. Local helper types: `NonTrivial`, `NonLockFree`.

## Control Flow
Control flow is mostly at namespace scope through declarations, macros, and compile-time assertions. For negative coverage, control flow ends at the expected compiler diagnostic instead of a successful translation.

## Dependencies
Included headers: `<atomic>`. DejaGNU directives: `dg-do compile { target c++20 }`, `dg-error "static assertion failed" "" { target *-*-* } 0`.

## Integration Points
The testcase plugs into libstdc++ atomics conformance coverage and relies on target capability filters to avoid running on unsupported atomic backends. Because `atomic_ref` aliases external storage, the test also integrates with object layout and cv-qualification rules of the referenced object.

## Risks
Compile-only coverage can miss runtime regressions that preserve signatures and type traits but change behavior. Negative tests only cover the specific rejected form encoded here; nearby invalid forms can still go untested.

## Test/Build Signals
Directive summary: `dg-do compile { target c++20 }`, `dg-error "static assertion failed" "" { target *-*-* } 0`. Diagnostic signal: the testcase expects a specific compiler error rather than a successful translation. Build signal: success is determined without a standalone runtime entry point.
