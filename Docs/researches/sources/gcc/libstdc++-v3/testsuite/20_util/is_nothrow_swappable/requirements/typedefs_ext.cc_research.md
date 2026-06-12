# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_swappable/requirements/typedefs_ext.cc

## Purpose
This compile-only extension test checks that the internal libstdc++ trait used by `is_nothrow_swappable` still models the standard trait base interface, including `value_type` and `type`.

## Important APIs/Data Structures
- Primary trait/API surface: `std::__is_nothrow_swappable`.
- Local helper/control functions: `void test01()`.

## Control Flow
Control flow is organized through helper functions `test01`, which exist mainly to trigger template instantiation or group assertions.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++11 } }`.
- The test depends on libstdc++ implementation internals such as `std::__is_nothrow_swappable`, not just public standard names.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_swappable`, so its outcome contributes to type-traits conformance coverage for that family.
- Internal libstdc++ entry points such as `std::__is_nothrow_swappable` make this an implementation-integration check in addition to a user-visible conformance test.

## Risks
- These requirement tests are intentionally narrow: they catch declaration-shape regressions but cannot prove the trait returns the correct boolean result.
- Because internal libstdc++ entry points are named directly, internal renaming or encapsulation changes would require synchronized test maintenance.

## Test/Build Signals
- `// { dg-do compile { target c++11 } }`
