# Research: sources/gcc/libquadmath/printf/_itoa.h

## Purpose
This header provides inline backward integer-to-ASCII conversion helpers used by formatting code. It converts unsigned machine words or 64-bit values into base-2..16 digit strings without dynamic allocation.

## Important APIs/Data Structures
- `static const char _itoa_lower_digits[16]`
- `static const char _itoa_upper_digits[16]`
- `_itoa_word (unsigned long value, char *buflim, unsigned int base, int upper_case)`
- `_itoa (uint64_t value, char *buflim, unsigned int base, int upper_case)`
- Both APIs write digits backward, returning the start pointer of the produced representation.

## Control Flow
1. Select the lowercase or uppercase digit table.
2. Switch on `base`.
3. Use specialized `SPECIAL` cases for bases `10`, `16`, and `8` to avoid repeated general-case modulus/division branching.
4. In each case, repeatedly emit `value % base` into the buffer while dividing until the quotient is zero.
5. Return the updated buffer pointer.

## Dependencies
- Standard integer types, notably `uint64_t`.
- Caller-managed output buffer with enough space for worst-case digits.
- Used as a header-only inline component by surrounding formatting code.

## Integration Points
- Supports libquadmath `printf` integer formatting paths.
- Pairs with `_itowa.h` for wide-character output.
- Can be used after higher-level sign/prefix handling and before locale-aware rewriting from `_i18n_number.h`.

## Risks
- No validation is performed beyond the documented `base` range; a bad caller can cause undefined formatting behavior.
- Backward writing is efficient but requires careful buffer-head management by callers.
- This helper only handles unsigned magnitude formatting; sign and alternate form prefixes are external responsibilities.

## Test/Build Signals
- Build signal: header-only and low-risk if standard integer typedefs are present.
- Functional signal: test base 8, 10, and 16 explicitly, plus edge values `0`, maximum `unsigned long`, and maximum `uint64_t`.
- Integration signal: verify correct uppercase/lowercase digit emission in `%x`/`%X` style formatting paths.
