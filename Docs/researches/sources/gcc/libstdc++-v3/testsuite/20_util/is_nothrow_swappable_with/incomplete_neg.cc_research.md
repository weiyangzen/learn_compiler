# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_swappable_with/incomplete_neg.cc

## Purpose
This negative compile test ensures `is_nothrow_swappable_with` rejects incomplete types in the specific contexts the implementation is expected to diagnose. It protects against silent acceptance paths that would defer or mask undefined or unsupported instantiations.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_nothrow_swappable_with`.
- Local types/data carriers under test: `class X;`.
- Local helper/control functions: `void test01()`.

## Control Flow
Control flow is organized through helper functions `test01`, which exist mainly to trigger template instantiation or group assertions. Expected diagnostics are part of the control flow: DejaGNU comments mark the exact expressions that must trigger errors, warnings, or must not produce a follow-on diagnostic.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_swappable_with`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- The expected failure text is compiler-dependent enough that wording changes can break the test even when trait semantics stay correct.
- Incomplete-type scenarios are easy to accidentally change when replacing compiler builtins with library SFINAE, so this case is a regression hotspot.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- `// { dg-error "must be a complete class" "" { target *-*-* } 0 }`
- `// { dg-prune-output "invalid use of incomplete type" }`
- `std::is_nothrow_swappable_with<X, int>(); // { dg-error "required from here" }`
- `std::is_nothrow_swappable_with<int, X>(); // { dg-error "required from here" }`
- `std::is_nothrow_swappable_with<X, X>(); // { dg-error "required from here" }`
