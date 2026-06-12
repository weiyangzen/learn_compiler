# Research: sources/linux/arch/powerpc/mm/book3s32/mmu.c

## Purpose
Implements the high-level MMU setup for 32-bit Book3S systems: BAT mappings, hash-table allocation, runtime instruction patching for low-level hash routines, and page-fault-time hash preload helpers.

## Important APIs/Data Structures
Important data structures are the global `BATS[8][2]`, the `bat_addrs[]` bookkeeping array, the early and final hash-table pointers (`early_hash`, `Hash`), hash geometry (`Hash_size`, `Hash_mask`, `hash_mb`, `hash_mb2`, `_SDR1`), and helper APIs such as `setbat()`, `mmu_mapin_ram()`, `MMU_init_hw()`, `MMU_init_hw_patch()`, and `__update_mmu_cache()`.

## Control Flow
Early setup finds or allocates BAT slots, maps low memory, and later hardens mappings with NX and RO transitions. Hash-table initialization sizes the HPTE table from total memory, allocates it with memblock, computes the patched constants, and then `MMU_init_hw_patch()` rewrites instruction fields inside `hash_low.S`. During runtime fault handling, `__update_mmu_cache()` decides whether to preload a hash entry through `hash_preload()` and `add_hash_page()`.

## Dependencies
Depends on generic MM, memblock, machine-descriptor progress callbacks, text patching helpers, section markers, low-level BAT update routines, and the exported assembler hash helpers.

## Integration Points
This file is the central coordinator for the Book3S32 hash MMU implementation. It feeds constants to `hash_low.S`, works with `tlb.c` for invalidation, and pairs with `mmu_context.c` for per-mm context state.

## Risks
The main risks are early-boot ordering and drift between the C-side hash geometry and the assembler patch sites. BAT sizing/protection logic is also subtle because it mixes execution permission, module holes, and debug-pagealloc constraints.

## Test/Build Signals
Build signal comes from `book3s32/Makefile`, which always includes this file for Book3S32 kernels. There is no dedicated self-test here; boot success and MMU fault behavior are the practical signals.
