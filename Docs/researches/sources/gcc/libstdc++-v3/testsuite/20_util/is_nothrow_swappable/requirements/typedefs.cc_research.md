# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_swappable/requirements/typedefs.cc

## Purpose
This compile-only requirement test checks the legacy trait protocol for `is_nothrow_swappable`: the trait must expose `value_type`, `type`, and the same nested typedefs through `type`. The file is intentionally minimal so a missing typedef or accidental dependency shows up immediately.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_nothrow_swappable`.
- Preprocessor control points: `__cpp_lib_is_swappable`.
- Local helper/control functions: `void test01()`.

## Control Flow
Control flow is organized through helper functions `test01`, which exist mainly to trigger template instantiation or group assertions.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.
- Driver/configuration hooks: `// { dg-add-options no_pch }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_swappable`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- These requirement tests are intentionally narrow: they catch declaration-shape regressions but cannot prove the trait returns the correct boolean result.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- `// { dg-add-options no_pch }`
