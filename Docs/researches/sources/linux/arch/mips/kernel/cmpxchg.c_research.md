# Research: sources/linux/arch/mips/kernel/cmpxchg.c

## Purpose
Implements small-width exchange and compare-exchange helpers by performing 8-bit and 16-bit updates inside a naturally aligned 32-bit word using `arch_cmpxchg` loops.

## Important APIs/Data Structures
Important functions are `__xchg_small` and `__cmpxchg_small`, with `__cmpxchg_small` exported for wider use.

## Control Flow
Both helpers compute the containing aligned 32-bit word, derive the bit shift and mask for the target subword, then loop on `arch_cmpxchg` until they can either replace the value or determine that the expected old value no longer matches.

## Dependencies
Depends on `asm/cmpxchg.h`, `linux/bitops.h`, endianness configuration, and an architecture-provided atomic `arch_cmpxchg` implementation for 32-bit words.

## Integration Points
Used by generic atomic and locking code paths that need byte- or halfword-sized exchange semantics on MIPS without dedicated native instructions for those widths.

## Risks
Atomic-subword emulation is alignment- and endianness-sensitive. A bad shift calculation or masking bug would cause atomic operations to corrupt neighboring bytes within the containing word.

## Test/Build Signals
Build signal is successful linkage of the exported helper. Runtime confidence comes from lockless and atomic primitive tests plus widespread synchronization usage across the kernel.
