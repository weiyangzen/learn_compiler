# Research: sources/linux/arch/arm64/include/asm/word-at-a-time.h

## Purpose
- Supplies ARM64 word-at-a-time scanning helpers and a fault-tolerant unaligned word load primitive.

## Important APIs/data structures
- `struct word_at_a_time`, `WORD_AT_A_TIME_CONSTANTS`, `has_zero()`, `prep_zero_mask()`, `create_zero_mask()`, `find_zero()`, and `zero_bytemask()` implement fast byte-search primitives for little-endian ARM64.
- `load_unaligned_zeropad()` performs an unaligned kernel-space word load and zero-fills bytes when the access crosses into an unmapped page.

## Control flow
- For little-endian builds the header uses bit tricks to detect zero bytes inside a machine word; big-endian builds reuse the generic implementation.
- `load_unaligned_zeropad()` temporarily enables asynchronous MTE tag-check override, performs an `ldr`, and relies on an exception-table fixup to zero-pad the result.

## Dependencies
- Depends on Linux bitops and wordpart helpers, generic uaccess support, MTE async-TCO helpers, and extable load fixup macros.

## Integration points
- Used by string and scanning code paths that want efficient zero-byte detection without per-byte branching.

## Risks
- The unaligned load helper is subtle because it blends MTE state manipulation with exception-table recovery.
- Endianness handling is split between a local and generic implementation, so accidental divergence mainly affects big-endian support.

## Test/build signals
- Compile-time branching on `__AARCH64EB__` is the primary build signal; runtime validation tends to come from string helper behavior.
