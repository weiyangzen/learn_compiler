# Research: sources/llvm-project/libc/test/src/__support/integer_literals_test.cpp

## Purpose
This file tests libc user-defined integer literal suffixes and `parse_bigint` string parsing.

## Important APIs/Data Structures
The tested literal operators are `_u8`, `_u16`, `_u32`, `_u64`, `_u128`, and `_u256`. Wide expected values use native `__uint128_t` when available or `UInt128` otherwise, plus `UInt<256>` for 256-bit values. `parse_bigint<T>` is tested with signed `Int<128>`.

## Control Flow
Each literal-width test compares decimal, hex, and binary literals at representative max values. The 128- and 256-bit tests build expected max values from smaller pieces and compare full-width literal parsing. `parse_bigint` tests valid strings with signs and base prefixes, then invalid null/empty inputs that should yield default construction.

## Dependencies
It depends on `integer_literals.h`, type property macros for native int128 detection, and the unit test framework.

## Integration Points
Integer literals are used throughout libc support tests and bit-representation code to express exact multiword constants. `parse_bigint` supports tests and internal helpers needing compile-independent wide integer constants.

## Risks
Literal tests are compile-time-heavy and rely on compiler support for large literal tokens and digit separators. Invalid parsing coverage is minimal and does not cover malformed non-empty strings beyond empty/null.

## Test/Build Signals
Passing confirms literal suffix parsing and signed bigint parsing produce exact fixed-width values for decimal, hexadecimal, and binary inputs.
