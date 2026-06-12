# Research: sources/llvm-project/libcxx/include/__charconv/tables.h

## Purpose

Stores constexpr lookup tables used by integer charconv conversion routines.

## Important APIs and Data Structures

Defines `__itoa::__base_2_lut`, `__base_8_lut`, `__base_16_lut`, powers of ten for 32-, 64-, and 128-bit values, and `__digits_base_10` pairs for two-digit decimal emission.

## Control Flow

There is no runtime control flow; conversion code indexes these tables to emit multiple digits or compare against powers of ten.

## Dependencies

Depends on config and `<cstdint>`, with 128-bit table use gated by platform support elsewhere.

## Integration Points

Consumed by `to_chars_base_10.h`, `to_chars_integral.h`, and `traits.h` for fast integer formatting and decimal parsing.

## Risks

A single incorrect table entry can corrupt conversions for many values. Index calculations in callers must stay synchronized with table widths and offsets.

## Test/Build Signals

Tests should include exhaustive small-value conversions, boundary powers of ten, base 2/8/16 chunked formatting, and 128-bit conversion tests when enabled.
