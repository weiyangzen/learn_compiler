# Research: sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/parse.rs

## Purpose
This file isolates the lexical front end of decimal-to-float parsing. It verifies that `parse_decimal` accepts the intended grammar and rejects malformed strings before any numeric conversion logic runs.

## Important APIs and Data Structures
The primary APIs are `parse_decimal` and the `ParseResult` enum variants `Valid` and `Invalid`. Expected successes are expressed with `Decimal::new(integer_digits, fractional_digits, exponent)`.

## Control Flow
`missing_pieces` checks structurally incomplete forms like `".e"` and `"1e"`. `invalid_chars` systematically inserts disallowed characters into otherwise valid strings at every position and asserts rejection. `valid` then confirms accepted forms across plain integers, leading-dot fractions, explicit signed exponents, empty integral or fractional halves, and a large all-zero exponent string that normalizes to exponent `0`.

## Dependencies
The file depends on `core::num::dec2flt::parse::{parse_decimal, Decimal}` and the `ParseResult` enum.

## Integration Points
This file is a child module of [`dec2flt/mod.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/mod.rs). It supplies grammar-level confidence before [`rawfp.rs`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgrust/rustc-lib/core/tests/num/dec2flt/rawfp.rs) and the end-to-end parse tests exercise numeric conversion.

## Risks
The coverage is syntactic, not semantic: it does not prove that accepted decimals convert correctly, only that tokenization and structural validation are correct. The large-exponent normalization case is particularly coupled to current parser overflow handling.

## Test/Build Signals
All signals are direct `#[test]` assertions on `Valid(...)` vs `Invalid`. There are no target-specific skips or extra build steps.
