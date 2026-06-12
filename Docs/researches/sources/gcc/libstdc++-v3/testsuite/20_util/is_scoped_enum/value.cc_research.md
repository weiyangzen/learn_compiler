# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_scoped_enum/value.cc

## Purpose
This is the main semantic regression test for `is_scoped_enum`. It exercises `std::is_scoped_enum`, `std::is_enum_v`, `std::is_scoped_enum_v` across a matrix of positive and negative cases and uses compile-time assertions to lock in the library's current interpretation of the trait.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_scoped_enum`, `std::is_enum_v`, `std::is_scoped_enum_v`.
- Preprocessor control points: `__cpp_lib_is_scoped_enum`.
- Local types/data carriers under test: `concept Is_scoped_enum`, `struct Incomplete_struct;`, `enum class E { e1, e2 };`, `enum class Ec : char { e1, e2 };`.
- Harness dependency: `testsuite_tr1.h` contributes `__gnu_test` helper categories such as `test_category`, `test_property`, and `test_relationship`.

## Control Flow
Most of the work happens at translation time through 27 `static_assert` checks. Representative assertions include `static_assert( Is_scoped_enum<E> );`, `static_assert( Is_scoped_enum<Ec> );`, `static_assert( ! Is_scoped_enum<U> );`.

## Dependencies
- Headers: `type_traits`, `testsuite_tr1.h`.
- Build mode signals: `// { dg-do compile { target c++23 } }`.
- Driver/configuration hooks: `// { dg-add-options no_pch }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_scoped_enum`, so its outcome contributes to type-traits conformance coverage for that family.
- It reuses shared fixture types from `testsuite_tr1.h`, tying the expected results to the common trait taxonomy used across many other `20_util` tests.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.
- Incomplete-type scenarios are easy to accidentally change when replacing compiler builtins with library SFINAE, so this case is a regression hotspot.

## Test/Build Signals
- `// { dg-do compile { target c++23 } }`
- `// { dg-add-options no_pch }`
- Contains 27 visible `static_assert` checks in the source file.
