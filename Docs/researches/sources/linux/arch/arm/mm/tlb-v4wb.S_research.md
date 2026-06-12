# Research: sources/linux/arch/arm/mm/tlb-v4wb.S

## Purpose
This file implements range-based TLB invalidation for ARMv4 processors with split I/D TLBs and a write buffer but without per-entry I-TLB invalidation symmetry, such as SA110-class systems.

## Important APIs/Data Structures
- Exports `v4wb_flush_user_tlb_range` and `v4wb_flush_kern_tlb_range`.
- Uses VMA/MM comparison macros and `VM_EXEC` checks to decide whether instruction-side invalidation is needed.
- Integrated via `v4wb_tlb_fns` in the central TLB function-table file.

## Control Flow
- The user path first confirms the target VMA belongs to the active address space.
- It drains the write buffer, checks `vm_flags` for executable mappings, optionally invalidates the I-TLB globally, then invalidates D-TLB entries page by page.
- The kernel path drains the write buffer, always invalidates the I-TLB globally, then loops over D-TLB entry invalidation.

## Dependencies
- Depends on `<asm/tlbflush.h>`, assembler utility macros, and `proc-macros.S`.
- Built when the ARMv4 write-buffered TLB backend is selected.

## Integration Points
- Registered in [`sources/linux/arch/arm/mm/tlb.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/mm/tlb.c) as `v4wb_tlb_fns`.
- Reached through generic ARM TLB flush operations.

## Risks
- The executable-vs-data split means incorrect `VM_EXEC` handling could leave stale instruction translations.
- Global I-TLB invalidation is broader than per-entry invalidation, so performance-sensitive changes need care.
- Barrier/write-buffer sequencing is architecture-specific.

## Test/Build Signals
- Build signal is successful assembly for `CONFIG_CPU_TLB_V4WB`.
- Runtime signal is correct mapping invalidation and code execution after permission/remap changes on SA110-style hardware.
- No dedicated tests are embedded here.

