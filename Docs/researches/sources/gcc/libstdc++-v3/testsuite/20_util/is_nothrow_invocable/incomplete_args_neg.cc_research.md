# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_invocable/incomplete_args_neg.cc

## Purpose
This negative compile test probes `is_nothrow_invocable` with incomplete argument and parameter types. It distinguishes truly invalid by-value uses from reference-based uses that should remain well-formed, making it a precision check for completeness rules.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_nothrow_invocable`, `std::is_nothrow_invocable_r`.
- Local types/data carriers under test: `class X;`.
- Local helper/control functions: `void test01()`, `void test02()`.

## Control Flow
Control flow is organized through helper functions `test01`, `test02`, which exist mainly to trigger template instantiation or group assertions. Expected diagnostics are part of the control flow: DejaGNU comments mark the exact expressions that must trigger errors, warnings, or must not produce a follow-on diagnostic.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_invocable`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- The expected failure text is compiler-dependent enough that wording changes can break the test even when trait semantics stay correct.
- Incomplete-type scenarios are easy to accidentally change when replacing compiler builtins with library SFINAE, so this case is a regression hotspot.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- `// { dg-error "must be a complete class" "" { target *-*-* } 0 }`
- `// { dg-prune-output "invalid use of incomplete type" }`
- `std::is_nothrow_invocable<int(X), X>(); // { dg-error "required from here" }`
- `std::is_nothrow_invocable<int(int, X), int, X>(); // { dg-error "required from here" }`
- `std::is_nothrow_invocable<int(int, X), X, int>(); // { dg-error "required from here" }`
