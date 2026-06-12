# Research: sources/linux/drivers/iommu/intel/svm.c

## Purpose
Implements Intel shared virtual memory domain support, binding process address spaces to devices through PASID and first-level page-table translation.

## Important APIs/Data Structures
Public functions are `intel_svm_check()` and `intel_svm_domain_alloc()`. Domain operations are `intel_svm_domain_ops` with `.set_dev_pasid` and `.free`. It uses `struct dmar_domain` for the SVA domain, `mmu_notifier` callbacks, and generic `dev_pasid_info` records.

## Control Flow
`intel_svm_check()` marks an IOMMU SVM-capable only if PASID and CPU paging-mode capabilities are compatible. Domain allocation validates device SVA support, allocates a `dmar_domain`, initializes lists/locks/cache tags, and registers an mmu notifier. `set_dev_pasid` checks PASID/ATS/PRI state, adds a device/PASID record, optionally swaps IOPF ownership, then programs a first-level PASID entry pointing at `mm->pgd`. MM release tears down every PASID entry with fault-ignore to prevent hardware from walking dying page tables. Range invalidation callbacks flush cache tags for affected translations.

## Dependencies
Depends on generic SVA/PASID infrastructure, Intel PASID programming, MMU notifier APIs, x86 paging feature checks, PCI ATS/PRI, IOPF replace helpers, cache-tag flushing, and page allocation helpers.

## Integration Points
Allocated by generic `iommu_sva` core through Intel `domain_alloc_sva` plumbing. It connects Linux `mm_struct` lifetime and TLB invalidation to Intel PASID first-level translations and PRQ fault delivery.

## Risks
SVA requires CPU and IOMMU page-walk feature compatibility, especially 1GB pages and LA57. MM release runs before page tables are cleared, so PASID teardown and invalidation ordering are critical. Non-PRI devices may use device-specific IOPF handling, which this file cannot verify.

## Test/Build Signals
Runtime validation includes successful SVA bind on PASID/ATS devices, PASID entry programming with `__pa(mm->pgd)`, mmu-notifier invalidation flushing, and clean unbind/mm release. Build depends on Intel IOMMU scalable-mode and SVA support.
