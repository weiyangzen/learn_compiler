# Research: sources/llvm-project/libcxx/test/std/utilities/const.wrap.class/ctad.compile.pass.cpp

## Purpose

This compile test verifies class-template argument deduction behavior for `std::constant_wrapper` with fixed-value array inputs, including string literals and arrays of structural class objects.

## Important APIs/Data Structures

The tested entity is `std::constant_wrapper<...>::value_type`. Fixtures include `arr`, string literal `"hello world"`, struct `S`, and array `s`.

## Control Flow

The file is entirely compile-time. Type aliases instantiate wrappers for each fixed value, and `static_assert` verifies the deduced `value_type` is the expected const array type with the correct extent.

## Dependencies

It includes `<type_traits>` and `<utility>`. It requires C++26.

## Integration Points

This file complements the explicit `cw_fixed` constructor tests by ensuring deduction exposes array values consistently through `constant_wrapper`.

## Risks

Array-to-pointer decay would be a serious regression: the tests explicitly require preserved array type and extent. String literal extent includes the null terminator.

## Test/Build Signals

Successful compilation in C++26 mode is the signal. Any deduction mismatch fails a `static_assert`.
