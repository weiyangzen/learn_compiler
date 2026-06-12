# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_swappable_with/value.cc

## Purpose
This is the main semantic regression test for `is_nothrow_swappable_with`. It exercises `std::is_nothrow_swappable_with` across a matrix of positive and negative cases and uses compile-time assertions to lock in the library's current interpretation of the trait.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_nothrow_swappable_with`.
- Preprocessor control points: `__cpp_lib_is_swappable`.
- Local types/data carriers under test: `struct T0 {};`, `struct T1`, `struct T2 {};`, `struct T3 {};`.
- Local helper/control functions: `void test01()`.
- Harness dependency: `testsuite_tr1.h` contributes `__gnu_test` helper categories such as `test_category`, `test_property`, and `test_relationship`.

## Control Flow
Most of the work happens at translation time through 27 `static_assert` checks. Representative assertions include `static_assert(test_property<is_nothrow_swappable_with, int&, int&>(true),`, `static_assert(test_property<is_nothrow_swappable_with, funny::T0,`, `static_assert(test_property<is_nothrow_swappable_with, funny::T0,`.

## Dependencies
- Headers: `type_traits`, `testsuite_tr1.h`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.
- Driver/configuration hooks: `// { dg-add-options no_pch }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_swappable_with`, so its outcome contributes to type-traits conformance coverage for that family.
- It reuses shared fixture types from `testsuite_tr1.h`, tying the expected results to the common trait taxonomy used across many other `20_util` tests.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- `// { dg-add-options no_pch }`
- Contains 27 visible `static_assert` checks in the source file.
