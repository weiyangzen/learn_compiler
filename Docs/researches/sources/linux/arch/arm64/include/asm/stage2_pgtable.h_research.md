# Research: sources/linux/arch/arm64/include/asm/stage2_pgtable.h

## Purpose
This header provides small arm64/KVM helpers for reasoning about stage-2 page-table depth and the minimum page-cache requirement for installing a stage-2 translation.

## Important APIs/data structures
Important macros are `stage2_pgtable_levels(ipa)`, `kvm_stage2_levels(mmu)`, and `kvm_mmu_cache_min_pages(mmu)`.

## Control flow
There is no runtime branching. The formulas encode two architectural facts: stage-2 can concatenate up to 16 entry-level tables, effectively resolving four extra address bits at the entry level; and KVM pre-allocates the entry-level table, so the page-cache minimum is one less than the total stage-2 level count.

## Dependencies
It depends on `linux/pgtable.h` and on KVM’s `vtcr` interpretation macros being available through included headers.

## Integration points
KVM’s stage-2 MMU setup and page-cache sizing use these definitions to plan page-table allocation for guest IPA space.

## Risks
These are small formulas but easy to misuse if stage-1 assumptions are applied directly to stage-2. A wrong level count would break KVM stage-2 walks or under-allocate required page tables.

## Test/build signals
Validation comes from KVM guest memory management across different IPA sizes and VTCR configurations. There are no local assertions.
