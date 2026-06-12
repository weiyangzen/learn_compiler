# Research: sources/linux/rust/syn/bigint.rs

## Purpose
This file implements a tiny decimal big-integer accumulator used for `LitInt::base10_digits()` style conversions.

## Important APIs/data structures
`BigInt` stores decimal digits as `Vec<u8>` in little-endian order. It provides `new`, `to_string`, and private `reserve_two_digits`. Arithmetic is implemented through `AddAssign<u8>` and `MulAssign<u8>`.

## Control flow
`to_string` walks digits in reverse, skipping leading zeroes and returning `"0"` for an empty or zero value. `reserve_two_digits` ensures enough capacity for small carry growth. Addition propagates carry while `increment > 0`; multiplication walks all digits, applying base multiplication and carry.

## Dependencies
The file depends only on `std::ops::{AddAssign, MulAssign}`.

## Integration points
Literal integer parsing code can multiply the accumulator by a base and add digits to produce base-10 text from binary, octal, decimal, or hexadecimal source forms without relying on fixed-width integers.

## Risks
The arithmetic assumes increments are less than 16 and bases are at most 16. It is specialized for digit text conversion, not general big-integer arithmetic. Misuse with larger values would produce incorrect carry behavior.

## Test/build signals
No tests are local to this file. Signals come from integer literal parsing tests, especially non-decimal and large literals whose value exceeds primitive integer widths.
