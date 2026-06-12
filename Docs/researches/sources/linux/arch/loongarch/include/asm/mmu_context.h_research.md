# Research: sources/linux/arch/loongarch/include/asm/mmu_context.h

## Purpose
Defines the LoongArch-side contract for ASID and address-space switching. The file comment highlights switch a mmu context. copyright (c) 2020-2022 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: cpu_context, asid_cache, cpu_asid, switch_mm_irqs_off, activate_mm, deactivate_mm
- structs: task_struct
- functions/hooks: asid_version_mask, asid_first_version, asid_valid, enter_lazy_tlb, get_new_mmu_context, init_new_context, atomic_update_pgd_asid, switch_mm_irqs_off, switch_mm, destroy_context
- inline ISA operations: csrwr

## Control Flow
Context-switch helpers derive or allocate an ASID, optionally request a TLB flush on rollover, publish the new PGD/ASID pair, and update the per-mm CPU mask while local interrupts stay disabled around the sensitive sequence.

## Dependencies
- includes: <linux/errno.h>, <linux/sched.h>, <linux/mm_types.h>, <linux/smp.h>, <linux/slab.h>, <asm/cacheflush.h>, <asm/tlbflush.h>, <asm-generic/mm_hooks.h>

## Integration Points
Integrated by the memory-management stack. Page-table setup, TLB management, direct-map access, sanitizers, and huge-page code all depend on these definitions being internally consistent.

## Risks
Address-translation mistakes are high impact here. Wrong PFN math, ASID handling, or fixmap boundaries can destabilize boot, corrupt memory, or create hard-to-reproduce TLB bugs.

## Test/Build Signals
Signals come from clean MM builds and from runtime paths that allocate page tables, switch address spaces, map pages, and trigger sanitizer or huge-page code without address faults.
