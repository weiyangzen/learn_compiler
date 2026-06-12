# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_invocable/value.cc

## Purpose
This is the main semantic regression test for `is_nothrow_invocable`. It exercises `std::is_nothrow_invocable_v`, `std::is_nothrow_invocable`, `std::is_nothrow_invocable_r_v` across a matrix of positive and negative cases and uses compile-time assertions to lock in the library's current interpretation of the trait.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_nothrow_invocable_v`, `std::is_nothrow_invocable`, `std::is_nothrow_invocable_r_v`, `std::is_nothrow_invocable_r`.
- Local types/data carriers under test: `struct T { T(int) { } };`, `struct NT { NT(int) noexcept { } };`, `struct Ex { explicit Ex(int) noexcept { } };`, `struct X { };`.
- Local helper/control functions: `constexpr bool is_nt_invocable()`, `constexpr bool is_nt_invocable_r()`, `void test01()`.

## Control Flow
Most of the work happens at translation time through 66 `static_assert` checks. Representative assertions include `static_assert(std::is_nothrow_invocable<T...>::value == result);`, `static_assert(std::is_nothrow_invocable_r<R, T...>::value == result);`, `static_assert( ! is_nt_invocable< func_type>(), "");`.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-do compile { target c++17 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_invocable`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.

## Test/Build Signals
- `// { dg-do compile { target c++17 } }`
- Contains 66 visible `static_assert` checks in the source file.
