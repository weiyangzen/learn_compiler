# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/arithmetic.operations/minus.pass.cpp

## Purpose
Tests the classic and transparent specializations of `std::minus` in `<functional>` for subtraction.

## Important APIs and Data Structures
Uses the fixed-type functor specialization, the C++14 transparent ``std::minus`<>` specialization, deprecated nested typedef checks in standard modes through C++17, runtime `assert`, and constexpr/static-assert calls in C++14 and later.

## Control Flow
`main` constructs the fixed functor, checks legacy argument/result typedefs when applicable, verifies the basic runtime case `3 - 2 == 1`, then constructs the transparent functor and checks mixed operand behavior including `f2(3, 2.5) == 0.5`. It also validates constexpr calls: `std::minus<int>()(3, 2) == 1` and `std::minus<>()(3.0, 2) == 1.0`.

## Dependencies
Depends on `<functional>`, `<type_traits>`, `<cassert>`, and `test_macros.h`. The file adds `_LIBCPP_DISABLE_DEPRECATION_WARNINGS` so legacy typedef checks remain visible without warning noise.

## Integration Points
These tests protect libc++'s `<functional>` arithmetic functor API, including the older adaptable-function typedef surface and the C++14 transparent-call behavior used by generic code.

## Risks
Regressions can appear as missing deprecated typedefs in older modes, loss of `constexpr`, incorrect return-type deduction for mixed operands, or accidental narrowing in the transparent specialization.

## Test and Build Signals
Passing is a normal runtime test with compile-time `static_assert`s in newer modes. The standard-version gates mean transparent and constexpr coverage only applies after C++11.
