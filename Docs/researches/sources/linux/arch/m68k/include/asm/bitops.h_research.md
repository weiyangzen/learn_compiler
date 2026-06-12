# Research: sources/linux/arch/m68k/include/asm/bitops.h

## Purpose
This header implements m68k-specific bit operations, including set/clear/change/test-and-modify primitives and fast bit scanning where the CPU supports suitable instructions.

## Important APIs/Data Structures
Core helpers are the `bset_*`, `bclr_*`, `bchg_*`, and `bf*` inline functions that map to `bset`, `bclr`, `bchg`, and bitfield instructions. Public arch-visible operations include `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`, `arch_test_bit`, `find_first_zero_bit`, `find_next_zero_bit`, `find_first_bit`, `find_next_bit`, `ffz`, `__ffs`, `ffs`, `fls`, and `__fls`. `xor_unlock_is_negative_byte()` supports lock release semantics.

## Control Flow
Control flow is mostly compile-time dispatch. `CONFIG_COLDFIRE` selects register-operand forms, `CONFIG_CPU_HAS_NO_BITFIELDS` selects simpler memory-operand or generic implementations, and otherwise the code chooses bitfield instructions, sometimes only for non-constant bit numbers. The scanning functions loop word-by-word until they find a candidate word, then use `bfffo` or generic helpers.

## Dependencies
The file depends on `linux/compiler.h`, `asm/barrier.h`, and several `asm-generic/bitops/*` helpers. It must be included only through `<linux/bitops.h>`.

## Integration Points
This header underpins generic kernel bitmaps, flags, scheduling helpers, ext2 atomic bit operations, and lock primitives on m68k.

## Risks
The code is performance-tuned and heavily CPU-feature-conditional, so subtle regressions are easy when changing instruction selection. It also embeds big-endian bit-numbering assumptions, for example in byte addressing and `xor_unlock_is_negative_byte`.

## Test/Build Signals
Signals come from generic bitops self-tests, filesystem bitmap users, lock correctness, and successful compilation across ColdFire and classic m68k configurations.
