# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_layout_compatible/value.cc

## Purpose
This is the main semantic regression test for `is_layout_compatible`. It exercises `std::is_layout_compatible_v`, `std::is_layout_compatible` across a matrix of positive and negative cases and uses compile-time assertions to lock in the library's current interpretation of the trait.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_layout_compatible_v`, `std::is_layout_compatible`.
- Preprocessor control points: `__cpp_lib_is_layout_compatible`.
- Local types/data carriers under test: `concept variable_template_is_correct`, `struct Incomplete;`, `enum E1 : int { };`, `enum E2 : int;`.

## Control Flow
Most of the work happens at translation time through 20 `static_assert` checks. Representative assertions include `static_assert( is_layout_compatible<void, void> );`, `static_assert( is_layout_compatible<int, int> );`, `static_assert( ! is_layout_compatible<int, int[]> );`.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++20 } }`.
- Driver/configuration hooks: `// { dg-add-options no_pch }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_layout_compatible`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.
- Incomplete-type scenarios are easy to accidentally change when replacing compiler builtins with library SFINAE, so this case is a regression hotspot.

## Test/Build Signals
- `// { dg-do compile { target c++20 } }`
- `// { dg-add-options no_pch }`
- Contains 20 visible `static_assert` checks in the source file.
