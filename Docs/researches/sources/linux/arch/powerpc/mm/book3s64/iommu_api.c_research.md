# Research: sources/linux/arch/powerpc/mm/book3s64/iommu_api.c

## Purpose
Implements per-`mm_struct` IOMMU preregistration support for Book3S64. It lets an address space pin or describe user or device memory for TCE or DMA-style consumers while tracking lifetime, overlap, and outstanding mappings.

## Important APIs/Data Structures
- `struct mm_iommu_table_group_mem_t`: the central registration object, holding address range, page-shift constraints, physical backing array, refcounts, and RCU lifetime state.
- Allocation and lookup APIs: `mm_iommu_new()`, `mm_iommu_newdev()`, `mm_iommu_lookup()`, `mm_iommu_get()`, `mm_iommu_put()`.
- Address translation helpers: `mm_iommu_ua_to_hpa()`, `mm_iommu_is_devmem()`.
- Lifetime counters: `used` for logical references and `mapped` for active IOMMU mappings.

## Control Flow
Creation funnels through `mm_iommu_do_alloc()`. For user memory it accounts locked VM, allocates an HPA array, pins pages with `pin_user_pages(FOLL_LONGTERM)`, derives the narrowest usable IOMMU page size, converts page references into physical addresses, and links the object into the MM's preregistered list after overlap checks. For device memory it skips page pinning and records a direct base HPA. Consumers can later look up or get an exact object, translate user addresses to HPAs, and increment `mapped` while DMA mappings are live. Teardown goes through `mm_iommu_put()`, which refuses to free an object while mappings remain, removes the object from the list under RCU, unpins pages, and releases locked-VM accounting.

## Dependencies
- Initialized from `mmu_context.c` through `mm_iommu_init()` when a new context is created.
- Uses generic MM pinning, page-dirtying, and RCU mechanisms but does not require other listed Book3S64 files for its core logic.
- Shares the `mm->context.iommu_group_mem_list` field with the broader MMU context lifecycle.

## Integration Points
- `mm_iommu_preregistered()` lets callers quickly check whether an MM has any preregistered ranges.
- `destroy_context()` in `mmu_context.c` asserts that this list is empty before final context destruction.
- The object API is exported broadly with `EXPORT_SYMBOL_GPL()`, so external IOMMU or VFIO-style code can own the actual mapping policy while this file owns MM-local bookkeeping.

## Risks
- Long-term page pinning plus overlap checks make leak handling critical; a failure after partial pinning must unwind both page pins and locked-VM accounting.
- The dual lifetime model of `used` and `mapped` prevents freeing while DMA mappings exist, but misuse by callers could still leave objects permanently busy.
- User-memory and device-memory registrations share one structure but have different invariants around `hpas` and `dev_hpa`, so the code depends on keeping those modes distinct.

## Test/Build Signals
- Almost every public entry point is `EXPORT_SYMBOL_GPL()`, signaling intended use by external subsystems rather than only local callers.
- Runtime warnings surface indirectly through `destroy_context()` if preregistered ranges outlive the MM.
- The file is only relevant when SPAPR TCE IOMMU support wires `mm_iommu_init()` into new-context creation.
