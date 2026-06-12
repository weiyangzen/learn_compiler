# Research: sources/gcc/libgrust/rustc-lib/core/src/num/dec2flt/parse.rs

## Purpose
`dec2flt/parse.rs` performs single-pass validation and decomposition of unsigned decimal float syntax into integral digits, fractional digits, and a bounded decimal exponent. It deliberately excludes sign handling and the `"inf"`/`"NaN"` spellings, which are handled in the parent module.

## Important APIs/Data Structures
- `enum Sign { Positive, Negative }`
- `struct Decimal<'a> { integral: &'a [u8], fractional: &'a [u8], exp: i64 }`
- `enum ParseResult<'a> { Valid(Decimal<'a>), ShortcutToInf, ShortcutToZero, Invalid }`
- `parse_decimal(s: &str) -> ParseResult`
- Internal helpers: `eat_digits`, `parse_exp`

## Control Flow
- `parse_decimal` first consumes leading digits.
- It then branches on the next byte:
  - end of input -> integer-only valid decimal
  - `e`/`E` -> exponent-only suffix, but only if at least one integral digit exists
  - `.` -> fractional path, requiring at least one digit on either side overall
  - anything else -> `Invalid`
- `parse_exp` handles optional exponent sign, requires digits only, strips leading exponent zeros, and returns:
  - `Valid(Decimal)` when the exponent fits the bounded fast path assumptions
  - `ShortcutToInf` or `ShortcutToZero` when the exponent is absurdly large and the value can be classified without exact arithmetic
  - `Invalid` on malformed syntax

## Dependencies
- `super::num::from_str_unchecked` to decode validated exponent digits.

## Integration Points
- `dec2flt/mod.rs` uses this output as the sole trusted parser state for later arithmetic.
- The parser’s guarantees are relied on by later code to avoid exponent overflow and unchecked digit parsing elsewhere.

## Risks
- The file warns that many downstream modules assume its invariants; changing grammar or exponent bounds can break later arithmetic safety.
- It does not handle signs or special float spellings, so callers must apply it in the right protocol.
- Overlong exponents are intentionally collapsed to shortcut classifications rather than preserved exactly.

## Test/Build Signals
- The file is designed around “never panic” behavior and conservative invalidation.
- The parent module notes `parse` has its own tests, implying direct parser coverage exists outside this file.
- Clear comments explain why the exponent is guaranteed to have fewer than 18 decimal digits in the `Valid` case.
