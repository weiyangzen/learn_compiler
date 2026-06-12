# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/abs.pass.cpp

## Purpose
This test validates `std::abs` overload selection and runtime behavior for signed integral and floating-point inputs. It emphasizes correct integer promotions and preservation of large `long long` values.

## Important APIs/Data Structures
The tested API is `std::abs`. `correct_size_int<T>` models the expected promotion rule: types smaller than `int` return `int`, otherwise the source type. `test_abs<Source, Result>()` asserts both return type and positive absolute result for `-5` and `5`.

## Control Flow
`main()` chooses a signed character type even on platforms where plain `char` is unsigned, then tests short, char, signed char, int, long, long long, fixed-width integer aliases, long double, double, and float. `test_big()` confirms a `long long` near the maximum is not narrowed through an `int` overload.

## Dependencies
The file includes C `<assert.h>`, `<cmath>`, `<cstdint>`, `<limits>`, `<type_traits>`, and `test_macros.h`.

## Integration Points
This file belongs to libc++'s `<cmath>` test coverage and complements `abs.verify.cpp`, which checks unsigned ambiguity diagnostics.

## Risks
Integer promotion behavior differs for typedefs such as `std::int8_t` depending on their underlying type and platform integer sizes, which is why the helper trait is needed. The test avoids the undefined `abs(min)` case.

## Test/Build Signals
Passing confirms overload result types, basic runtime absolute values, and no narrowing of large `long long` inputs through an incorrect overload.
