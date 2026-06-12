# Research: sources/linux/arch/powerpc/mm/book3s32/mmu_context.c

## Purpose
Manages 32-bit Book3S MMU context IDs and per-mm segment state. It allocates VSID-backed context numbers from a bitmap, initializes new mm contexts, and switches hardware state on context changes.

## Important APIs/Data Structures
Important APIs are `__init_new_context()`, `init_new_context()`, `__destroy_context()`, `destroy_context()`, `mmu_context_init()`, and `switch_mmu_context()`. Core data are `context_map[]`, `next_mmu_context`, and the per-mm fields `mm->context.id` and `mm->context.sr0`.

## Control Flow
`mmu_context_init()` reserves context 0 for the kernel and seeds the allocator. New contexts are allocated by scanning the bitmap for a zero bit, then `init_new_context()` derives `sr0` and adds KUEP/KUAP bits as needed. `switch_mmu_context()` validates the target context, updates user segments, optionally updates Abatron state, and programs SDR1 on systems without a hardware HPTE table.

## Dependencies
Depends on `asm/mmu_context.h`, bit operations, segment update helpers, and feature checks such as KUEP/KUAP and `MMU_FTR_HPTE_TABLE`.

## Integration Points
This file integrates directly with scheduler/MM context switches and supplies the context IDs consumed by the hash/TLB code in the rest of Book3S32 MMU support.

## Risks
Bitmap allocation is simple but global, so misuse of preemption control around context destruction or future scaling changes could introduce reuse races. Hardware programming in `switch_mmu_context()` is also sensitive to feature detection.

## Test/Build Signals
It is always built for Book3S32 according to the local Makefile and exports context helper symbols for wider MM code. No dedicated test is present in the listed subset.
