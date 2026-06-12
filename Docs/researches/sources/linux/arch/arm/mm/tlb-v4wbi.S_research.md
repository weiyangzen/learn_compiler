# Research: sources/linux/arch/arm/mm/tlb-v4wbi.S

## Purpose
This file provides TLB range flushing for ARMv4/v5 processors with split I/D TLBs and a write buffer, including per-entry invalidation of instruction and data sides for ARM920/926/XScale-style systems.

## Important APIs/Data Structures
- Exports `v4wbi_flush_user_tlb_range` and `v4wbi_flush_kern_tlb_range`.
- Uses VMA/MM and `VM_EXEC` helper macros to restrict user flushes to the active MM and to decide when an I-TLB entry must be invalidated.
- Consumed through `v4wbi_tlb_fns` in the TLB dispatch file.

## Control Flow
- The user path checks the active MM, drains the write buffer, aligns the range, and then invalidates I-TLB entries conditionally on `VM_EXEC` plus D-TLB entries unconditionally for each page.
- The kernel path drains the write buffer and invalidates both instruction and data TLB entries page by page across the aligned range.

## Dependencies
- Depends on ARM assembler support, `<asm/tlbflush.h>`, and `proc-macros.S`.
- Built for `CONFIG_CPU_TLB_V4WBI` and related reuse such as Feroceon.

## Integration Points
- Registered by [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c) into `struct cpu_tlb_fns`.
- Used indirectly by generic ARM MM/TLB invalidation paths.

## Risks
- Per-page instruction/data invalidation is more precise but easier to get wrong if alignment or `VM_EXEC` handling changes.
- This backend is reused by several CPU families, so hardware assumptions need to remain conservative.

## Test/Build Signals
- Successful assembly for affected ARMv4/v5 builds is the immediate build signal.
- Runtime signal is correct invalidation after unmaps or permission changes, especially for executable user mappings.
- No file-local tests exist.

