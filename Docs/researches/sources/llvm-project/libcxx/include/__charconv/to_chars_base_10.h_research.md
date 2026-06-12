# Research: sources/llvm-project/libcxx/include/__charconv/to_chars_base_10.h

## Purpose

Implements fast decimal digit emission helpers used by integer `to_chars`.

## Important APIs and Data Structures

Defines `__itoa::__append1` through `__append10`, `__base_10_u32`, `__base_10_u64`, optional `__pow_10`, and `__base_10_u128` for 128-bit values.

## Control Flow

Small append helpers emit fixed-width groups using the two-digit table. Wider conversion splits values into powers-of-ten chunks, emitting leading groups without padding and following groups with fixed width.

## Dependencies

Depends on `copy_n`, assertions, charconv tables, config, `<cstdint>`, and `<limits>`.

## Integration Points

Used by `__itoa::__traits` and integer `to_chars` to convert unsigned magnitudes after sign handling.

## Risks

Chunk boundaries and fixed-width padding are easy to get wrong, especially for 64- and 128-bit values. The 128-bit path depends on exact powers-of-ten indexing.

## Test/Build Signals

Tests should cover decimal conversion around every power of ten, maximum 32/64/128-bit values, buffer boundaries, constexpr C++23 use, and no leading zeroes except for value zero.
