# Research: sources/gcc/libstdc++-v3/include/decimal/decimal.h

## Purpose
This header supplies inline implementations for libstdc++ decimal floating-point support following ISO/IEC TR 24733. It fleshes out constructors, compound assignment, helper conversions, decimal construction from coefficient/exponent pairs, arithmetic operators, and comparison operators for `decimal32`, `decimal64`, and `decimal128`.

## Important APIs/Data Structures
The visible API surface is centered on the decimal types’ inline member definitions and a large macro-generated family of free functions. Important functions include cross-width constructors, `operator+=/-=/\*=//=` for decimal and integral operands, conversion helpers such as `decimal32_to_long_long`, `decimal_to_float`, and `decimal_to_long_double`, the `make_decimal32/64/128` helpers, unary `+` and `-`, binary arithmetic operators across decimal widths and integer types, and comparison operators across the same combinations. All of these ultimately use the decimal types’ internal `__getval()` and `__setval()` hooks.

## Control Flow
Most functions are very thin wrappers around the underlying decimal value representation. Compound assignment and arithmetic operators read operands with `__getval()`, apply the built-in decimal operation, and store the result with `__setval()`. `make_decimal*` is the main procedural logic: it chooses a decimal multiplier based on the sign of the exponent, loops `abs(exponent)` times multiplying an accumulator, and then multiplies by the coefficient to form the result. Comparison operators simply compare the underlying values directly.

## Dependencies
The file has no direct includes and assumes the decimal types themselves have already been declared by an outer header. It is guarded by `_GLIBCXX_DECIMAL_IMPL` and depends on compiler support for decimal floating constants such as `1.E-1DF`, `1.E1DD`, and `1.E1DL`.

## Integration Points
This is an implementation companion for libstdc++ decimal headers rather than a standalone public declaration file. It integrates with compiler-provided decimal floating-point support and with the decimal class declarations that expose `__getval` and `__setval`. The namespace placement under `std::decimal` shows it is intended to complete the standard-library-facing decimal API.

## Risks
The file relies heavily on macros to generate overload sets, which improves coverage but makes mistakes easy to replicate broadly. `make_decimal*` uses linear exponent loops rather than exponentiation by squaring, so very large exponents imply avoidable runtime work. Portability is also constrained by dependence on compiler decimal floating-point extensions.

## Test/Build Signals
A major build signal is the use of decimal literal suffixes `DF`, `DD`, and `DL`, which require frontend support. The header is inline-heavy, so link failures are unlikely; semantic correctness must come from arithmetic and conversion tests across all three decimal widths and mixed decimal/integer operations. Comparison overload completeness is another important test surface.
