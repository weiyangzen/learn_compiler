# Research: sources/linux/arch/arm/include/asm/bitops.h

## Purpose
Provides ARM-specific atomic and non-atomic bit operations, endian-aware bit search helpers, and architecture selection between inline IRQ-masked operations and assembly implementations.

## Important APIs/data structures
- Inline atomic helpers `____atomic_set_bit()`, `____atomic_clear_bit()`, `____atomic_change_bit()`, and test-and-* variants.
- External assembly hooks `_set_bit`, `_clear_bit`, `_change_bit`, `_test_and_set_bit`, `_test_and_clear_bit`, `_test_and_change_bit`.
- Search helpers `_find_first_*_le/be`, `_find_next_*_le/be` and macros mapping them to native endianness.
- Integration with generic bitops helpers for `ffs`, `fls`, `hweight`, locking, LE/ext2 semantics.

## Control flow
For UP/non-SMP constant bit numbers, some atomic ops compile to small inline IRQ-disabled sequences. On SMP or non-constant paths they route to out-of-line assembly helpers. Endianness macros choose little-endian or big-endian bit-search backends, while ARMv5+ prefers compiler builtins for `ffs/fls`-style operations.

## Dependencies
Depends on `asm/barrier.h`, Linux compiler/IRQ helpers, and several `asm-generic/bitops/*` headers. It assumes inclusion only through `<linux/bitops.h>`.

## Integration points
This is the ARM backend for generic kernel bit operations and is used by lock-free bitmaps, page flags, scheduler masks, and filesystem helpers like ext2 atomic bit setting.

## Risks
The header mixes inline C, assembly externs, SMP-specific selection, and endian-dependent semantics, so subtle API mismatches are possible. Comments stress that privileged instructions and atomicity assumptions make this unsuitable for userspace inclusion.

## Test/build signals
Build signal is successful integration with the generic bitops framework. Runtime validation is distributed across all bitmap and flag users in the kernel.
