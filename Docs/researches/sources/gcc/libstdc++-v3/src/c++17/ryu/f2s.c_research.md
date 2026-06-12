# Research: sources/gcc/libstdc++-v3/src/c++17/ryu/f2s.c

## Purpose
Implements the Ryu shortest-decimal conversion for finite, non-zero `float` values. It mirrors the double path but uses 32-bit arithmetic where possible and emits at most 9 significant digits.

## Important APIs/Data Structures
- `floating_decimal_32`: decimal mantissa/exponent/sign container.
- `f2d(...)`: core float binary-to-decimal converter.
- `to_chars(floating_decimal_32, char*)`: scientific-notation output writer.
- `floating_to_fd32(float)`: entry point that decodes IEEE bits and invokes `f2d`.

## Control Flow
`floating_to_fd32` bit-casts the input float, extracts sign/mantissa/exponent, and aborts for zero or exceptional encodings. `f2d` computes the legal decimal interval, rescales by powers of five using 32-bit-friendly helpers, tracks trailing-zero information for ties, removes redundant decimal digits, and rounds. `to_chars` then serializes the mantissa with `DIGIT_TABLE`, inserts a decimal point when needed, and writes a two-digit signed exponent.

## Dependencies
- Uses math helpers such as `log10Pow2`, `log10Pow5`, and `pow5bits`.
- Depends on `mulPow5InvDivPow2`, `mulPow5divPow2`, and divisibility helpers from `f2s_intrinsics.h`.
- Uses `DIGIT_TABLE` for pairwise output copying.

## Integration Points
This file is the single-precision companion to `d2s.c` within the libstdc++ Ryu formatting subsystem. It supplies normalized decimal data for any higher-level `float` formatting logic that wants a fast shortest-round-trip representation.

## Risks
- Special values are not handled locally; caller filtering is required.
- The algorithm relies on exact trailing-zero reasoning and tie handling, especially around `lastRemovedDigit`.
- Clang-specific modulo workarounds indicate compiler codegen sensitivity.

## Test/Build Signals
- `RYU_DEBUG` enables verbose tracing.
- The exponent formatting path assumes a two-digit decimal exponent range, matching float’s bounds.
- The file is a smaller arithmetic specialization of the same Ryu invariants used by the double path.
