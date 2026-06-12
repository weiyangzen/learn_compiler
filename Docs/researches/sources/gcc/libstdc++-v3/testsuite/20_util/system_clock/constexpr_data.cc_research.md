# Research: sources/gcc/libstdc++-v3/testsuite/20_util/system_clock/constexpr_data.cc

## Purpose
Checks that `std::chrono::system_clock::is_steady` is available as constexpr member data in C++11 mode.

## Important APIs/data structures
- `std::chrono::system_clock`.
- Static data member `system_clock::is_steady`.
- Helper struct `__gnu_test::constexpr_member_data`.

## Control flow
- The helper template forms a nested `_Concept` whose `__constraint()` initializes a `constexpr` variable from `_Ttesttype::is_steady`.
- `main()` instantiates this helper for `std::chrono::system_clock`.
- Compilation fails if `is_steady` is not a constant expression.

## Dependencies
- Public header: `<chrono>`.
- Testsuite helper header: `testsuite_common_types.h`.

## Integration points
- Parallel to `steady_clock/constexpr_data.cc`, but aimed at the non-steady clock type.
- Guards chrono trait usability in C++11 mode.

## Risks
- The test proves constexpr availability but not that `is_steady` has the expected `false` value for `system_clock`.
- Uses older concept-emulation style that adds ceremony around a narrow property.

## Test/build signals
- `// { dg-do compile { target c++11 } }`.
- Passing is compile-time only.
