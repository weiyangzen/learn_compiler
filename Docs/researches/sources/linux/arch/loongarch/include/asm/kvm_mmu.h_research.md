# Research: sources/linux/arch/loongarch/include/asm/kvm_mmu.h

## Purpose
Defines the LoongArch-side contract for KVM MMU/TLB translation helpers. The file comment highlights copyright (c) 2020-2023 loongson technology corporation limited.

## Important APIs/Data Structures
- macros/constants: KVM_MMU_CACHE_MIN_PAGES, KVM_PAGE_WRITEABLE, _KVM_FLUSH_PGTABLE, _KVM_HAS_PGMASK, kvm_pfn_pte, kvm_pte_pfn
- structs: kvm_ptw_ctx, list_head
- typedefs/aliases: kvm_pte_t, kvm_ptw_ctx, ops
- functions/hooks: kvm_set_pte, kvm_pte_young, kvm_pte_huge, kvm_pte_dirty, kvm_pte_writeable, kvm_pte_mkyoung, kvm_pte_mkold, kvm_pte_mkdirty, kvm_pte_mkclean, kvm_pte_mkhuge

## Control Flow
The header defines guest/host execution handoff points rather than a single path: vCPU run loops, irqchip delivery, MMIO completion, CSR emulation, and interrupt injection are split into focused helpers that other KVM code composes.

## Dependencies
- includes: <linux/kvm_host.h>, <asm/pgalloc.h>, <asm/tlb.h>
- configuration toggles referenced directly: CONFIG_PGTABLE_LEVELS

## Integration Points
Integrated by the LoongArch KVM implementation, where these declarations bridge guest CPU state, virtual interrupt controllers, MMIO exits, and paravirtual interfaces.

## Risks
These definitions sit on virtualization boundaries. A mismatched bitfield, stale register layout, or wrong interrupt model can corrupt guest state or make guest exits impossible to debug.

## Test/Build Signals
Primary signals are successful LoongArch KVM builds plus guest bring-up paths that exercise exits, interrupt injection, MMIO completion, and vCPU state save/restore.
