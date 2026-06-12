# Research: sources/llvm-project/libc/fuzzing/math/Compare.h

## Purpose
Provides value comparison helpers for math differential fuzzers.

## Important APIs/data structures
Defines overloaded `ValuesEqual` templates for floating-point and integral types. Floating-point comparison uses `FPBits<T>`; integral comparison uses `==`.

## Control flow
For floating-point values, if either operand is NaN, both must be NaN. Otherwise, bit patterns must match exactly. Integral values compare directly.

## Dependencies
Depends on LLVM libc type traits and `FPBits`.

## Integration points
Included by single-input and two-input differential helper headers.

## Risks
Exact bitwise comparison is intentionally strict and will flag differences such as signed zero or NaN payload differences except the NaN path only checks both are NaN.

## Test/build signals
Differential fuzzers using this helper trap when compared functions disagree under these equality rules.
