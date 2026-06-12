# Research: sources/linux/arch/powerpc/include/asm/tlb.h

## Purpose
PowerPC MMU gather and page-table teardown helpers that choose the right flush behavior for hash versus radix MMUs. The header comment frames it as TLB shootdown specifics for powerpc book3s: Hash does not use the linux page-tables, so we can avoid.

## Important APIs/Data Structures
Key callable entry points include `Copyright`, `tlb_flush`, `__tlb_remove_tlb_entry`, `mm_is_core_local`, `cpumask_subset`, `mm_is_thread_local`, `cpumask_test_cpu`, `cpumask_equal`. Important compile-time constants/macros include `_ASM_POWERPC_TLB_H`, `__tlb_remove_tlb_entry`, `tlb_flush`, `tlb_needs_table_invalidate`, `arch_supports_page_table_move`. Its direct include surface ties it to `linux/pgtable.h`, `asm/page.h`, `asm/mmu.h`, `linux/pagemap.h`, `asm-generic/tlb.h`. The important contract is how the header names address-space limits, page-table or TLB side effects, and memory-attribute transitions that later MM code must obey.

## Control Flow
Control flow is driven by the surrounding MM code: address or page metadata is checked first, then helpers from this header determine whether to touch user mappings, alter page permissions, flush TLB state, or interpret task-size boundaries before returning to the caller.

## Dependencies
Direct include dependencies are `linux/pgtable.h`, `asm/page.h`, `asm/mmu.h`, `linux/pagemap.h`, `asm-generic/tlb.h`. Conditional compilation is visibly shaped by `CONFIG_PPC_BOOK3S_32`, `CONFIG_SMP`, `CONFIG_PPC_BOOK3S_64`. The MM-facing headers depend on page, MMU, and access-control definitions from the wider architecture tree, and they are only meaningful when the matching low-level assembly and MM implementation exist.

## Integration Points
Integration happens through the MM, DMA/IOMMU, fault, and TLB-management code that consumes these limits, flag bits, and helper routines while modifying live mappings or interpreting user-space addresses.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site. MM-facing mistakes are especially dangerous because a bad access check, TLB rule, or task-size constant can become a security bug, data corruption, or intermittent crash.

## Test/Build Signals
The first build signal is whether the relevant configuration gates become active: `CONFIG_PPC_BOOK3S_32`, `CONFIG_SMP`, `CONFIG_PPC_BOOK3S_64`. Signals include correct page-attribute transitions, fault-free user copy paths, stable TLB teardown, and expected task address-space boundaries under 32-bit and 64-bit configurations. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `Copyright`, `tlb_flush`, `__tlb_remove_tlb_entry`, `mm_is_core_local`.
