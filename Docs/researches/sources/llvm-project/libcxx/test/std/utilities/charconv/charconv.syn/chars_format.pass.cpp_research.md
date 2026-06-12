# Research: sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.syn/chars_format.pass.cpp

## Purpose

This lit test verifies that `std::chars_format` behaves as the specified bitmask enum for `<charconv>`, including `general == fixed | scientific`.

## Important APIs/Data Structures

The tested API is `std::chars_format` and its bitwise operators: `~`, `&`, `|`, `^`, `&=`, `|=`, and `^=`. The test also inspects `std::underlying_type`.

## Control Flow

`constexpr bool test()` performs mutations and assertions on local `chars_format` values, then `main` runs it both at runtime and in `static_assert`. Global `static_assert`s verify operator return types.

## Dependencies

It includes `<cassert>`, `<charconv>`, `<type_traits>`, and `test_macros.h`. The file is unsupported before C++17 because `<charconv>` is not available in earlier modes.

## Integration Points

This is a synopsis-level test under `charconv.syn`, ensuring the public enum and operators exposed by libc++'s `<charconv>` header match the standard surface expected by other charconv tests and users.

## Risks

Bit values are intentionally unspecified, but disjointness and composition are required. Incorrect operator return/reference types would break generic bitmask usage even if simple formatting tests still pass.

## Test/Build Signals

Passing compile-time assertions prove the operators are constexpr-friendly and correctly typed. Runtime assertions are redundant confirmation for lit execution.
