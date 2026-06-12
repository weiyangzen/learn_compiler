# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_invocable/requirements/typedefs.cc

## Purpose
This compile-only requirement test checks the legacy trait protocol for `is_nothrow_invocable`: the trait must expose `value_type`, `type`, and the same nested typedefs through `type`. The file is intentionally minimal so a missing typedef or accidental dependency shows up immediately.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_nothrow_invocable`, `std::is_base_of_v`, `std::is_nothrow_invocable_r`.
- Local helper/control functions: `void test01()`, `void test02()`.

## Control Flow
Most of the work happens at translation time through 2 `static_assert` checks. Representative assertions include `static_assert( std::is_base_of_v<std::false_type, test_type> );`, `static_assert( std::is_base_of_v<std::false_type, test_type> );`.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_invocable`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- These requirement tests are intentionally narrow: they catch declaration-shape regressions but cannot prove the trait returns the correct boolean result.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- Contains 2 visible `static_assert` checks in the source file.
