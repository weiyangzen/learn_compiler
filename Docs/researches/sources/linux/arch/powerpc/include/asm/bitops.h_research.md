# Research: sources/linux/arch/powerpc/include/asm/bitops.h

## Purpose
Implements PowerPC atomic and non-atomic bit operations, including big-endian bit numbering helpers and lock-aware variants. It is the architecture backend for `<linux/bitops.h>` on PowerPC.

## Important APIs/Data Structures
Important pieces are the endian-oriented macros `PPC_BIT*`, macro-generated helpers `set_bits`, `clear_bits`, `change_bits`, test-and-* variants, public wrappers like `arch_set_bit`, `arch_test_and_set_bit_lock`, `arch_xor_unlock_is_negative_byte`, and the imported generic helpers for ffz/ffs/fls/hweight/sched/ext2 operations.

## Control Flow
Atomic bit operations use `PPC_LLARX`/`PPC_STLCX` retry loops with optional acquire/release barriers. PPC32 can take an optimized `rlwinm` path for constant clear masks, and the header then layers generic non-atomic and utility bitops on top.

## Dependencies
Depends on `asm-compat.h`, `synch.h`, `barrier.h`, and generic bitops headers. It must be included only through `<linux/bitops.h>`, enforced by the `_LINUX_BITOPS_H` check.

## Integration Points
Used everywhere the kernel manipulates bitmaps, flags, page bits, or lock bits on PowerPC. Filesystems and scheduler code also depend on the endian-aware layout macros defined here.

## Risks
Bit numbering on big-endian PowerPC is easy to misuse, especially for multiword bitmaps or code assuming little-endian layouts. The mixed PPC32/PPC64 asm paths and lock-barrier semantics are also high-risk correctness areas.

## Test/Build Signals
Build signal is successful compilation of widespread bitops users. Runtime confidence comes from lock bit correctness, bitmap-heavy subsystem behavior, and architecture bitops selftests if enabled.
