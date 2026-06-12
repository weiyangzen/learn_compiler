# Research: sources/linux/arch/arm/mm/tlb-v4.S

## Purpose
This file supplies TLB range flush operations for ARMv4 processors that have split I/D TLBs but no write buffer, specifically the ARM720T-style backend.

## Important APIs/Data Structures
- Exports `v4_flush_user_tlb_range` and `v4_flush_kern_tlb_range`.
- Uses VMA-to-active-MM comparison macros and page-alignment logic from the ARM assembler support headers.
- The internal local label `.v4_flush_kern_tlb_range` is optionally wrapped in a CFI-visible function symbol depending on `CONFIG_CFI`.

## Control Flow
- User-range invalidation checks whether the flushed VMA belongs to the active address space; if not, it exits early.
- Both user and kernel paths align start addresses down, iterate page by page, and invalidate the matching TLB entry with the ARMv4 CP15 opcode.
- The kernel function is either an alias or a trampoline to the internal shared loop body.

## Dependencies
- Depends on `<asm/tlbflush.h>`, assembler helpers, and `proc-macros.S`.
- Selected only for the v4 write-through TLB backend.

## Integration Points
- Registered as `v4_tlb_fns` in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c).
- Called indirectly through the CPU TLB function table by the ARM MM subsystem.

## Risks
- The CFI/non-CFI dual definition of `v4_flush_kern_tlb_range` is easy to break if symbol naming changes.
- Lack of explicit write-buffer handling is correct only for the targeted hardware model.
- Off-by-one errors in range handling would manifest as stale mappings.

## Test/Build Signals
- Successful assembly with and without `CONFIG_CFI` is an important build check.
- Runtime validation is correct TLB invalidation on ARM720T-class processors.
- No unit tests live in this file.

