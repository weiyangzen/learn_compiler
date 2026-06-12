# Research: sources/linux/include/uapi/linux/bits.h

## Purpose
`bits.h` provides low-level UAPI bitmask construction macros for generating contiguous masks over unsigned long, unsigned long long, and 128-bit-style values. These macros are building blocks for other public headers that need stable mask expressions.

## Important APIs/data structures
- `__GENMASK(h, l)` creates an unsigned-long mask covering bits `h` down through `l`.
- `__GENMASK_ULL(h, l)` creates an unsigned-long-long mask covering bits `h` down through `l`.
- `__GENMASK_U128(h, l)` creates a 128-bit mask using `_BIT128()`.
- The macros depend on lower-level helpers/macros:
  - `_UL(0)` and `_ULL(0)` for correctly typed all-ones values after bitwise inversion.
  - `__BITS_PER_LONG` and `__BITS_PER_LONG_LONG` for right-shift bounds.
  - `_BIT128()` for 128-bit mask generation.

## Control flow
The header has no control flow. Macro expansion follows this pattern:
- Build an all-ones value in the target integer width.
- Shift left by the low bit to clear lower bits.
- Shift right based on the high bit to clear upper bits.
- Combine both halves with `&` to leave only the requested contiguous range.
- For 128-bit masks, compute the range as `(_BIT128(h) << 1) - _BIT128(l)`.

## Dependencies
- Does not include the headers that define `_UL`, `_ULL`, `_BIT128`, `__BITS_PER_LONG`, or `__BITS_PER_LONG_LONG`; it expects the surrounding UAPI include stack to provide them.
- Macro arguments must be valid compile-time bit positions for the selected type width.

## Integration points
- Used by UAPI headers that need architecture-correct bit masks without open-coding width-specific constants.
- Complements public `BIT()`/`GENMASK()` style interfaces by providing implementation-level forms.
- The 128-bit form supports headers that expose wider hardware or ABI bitfields.

## Risks
- Invalid arguments such as `h < l`, negative bit indexes, or indexes outside the target width can produce undefined shifts or nonsensical masks.
- Macro arguments are evaluated more than once in the 128-bit variant, so callers should pass side-effect-free expressions.
- Because required helper macros are not included here, isolated inclusion may fail depending on include order.
- These are double-underscore implementation macros. Public headers should expose safer wrappers where possible.

## Test/build signals
- Compile tests should include this header through the normal UAPI bitops include stack and verify all helper macros resolve.
- Constant-expression tests should assert masks for edge ranges such as bit 0, top bit, full word, and middle slices.
- Architecture tests should cover 32-bit and 64-bit `unsigned long` configurations.
- 128-bit mask users should compile-test toolchains and architectures where `_BIT128()` is supported.
