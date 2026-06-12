# Research: sources/linux/mm/hmm.c

## Purpose

`hmm.c` implements heterogeneous memory management range faulting and DMA mapping helpers. It lets device drivers inspect or fault CPU page tables into an HMM PFN array, preserve selected PFN input/output flags, report device-private mappings owned by the caller, and map resulting physical pages for DMA with support for IOVA and PCI peer-to-peer DMA.

## Important APIs/Data Structures

- Main range API: `hmm_range_fault(struct hmm_range *range)`.
- DMA helpers: `hmm_dma_map_alloc()`, `hmm_dma_map_free()`, `hmm_dma_map_pfn()`, and `hmm_dma_unmap_pfn()`.
- Internal walk state: `struct hmm_vma_walk` with `struct hmm_range *range` and `last` restart address.
- Walk operations: `hmm_vma_walk_pud()`, `hmm_vma_walk_pmd()`, `hmm_vma_walk_hole()`, `hmm_vma_walk_hugetlb_entry()`, and `hmm_vma_walk_test()` registered in `hmm_walk_ops`.
- PFN flags include `HMM_PFN_VALID`, `HMM_PFN_WRITE`, `HMM_PFN_ERROR`, `HMM_PFN_REQ_FAULT`, `HMM_PFN_REQ_WRITE`, `HMM_PFN_DMA_MAPPED`, `HMM_PFN_P2PDMA`, `HMM_PFN_P2PDMA_BUS`, and order bits encoded with `HMM_PFN_ORDER_SHIFT`.
- DMA state lives in `struct hmm_dma_map`, including `pfn_list`, optional `dma_list`, `dma_entry_size`, and `struct dma_iova_state`.

## Control Flow

`hmm_range_fault()` requires the caller to hold the target `mm` lock, checks the range's `mmu_interval_notifier` sequence for invalidation, and calls `walk_page_range()` from the last unprocessed address to `range->end`. If the walk returns `-EBUSY` after faulting or waiting on migration, it restarts from `hmm_vma_walk.last`; otherwise it returns the final status.

The walker fills `range->hmm_pfns` page by page. Holes go through `hmm_vma_walk_hole()`, which either faults missing pages when requested or records zero/error status. PTE handling in `hmm_vma_handle_pte()` distinguishes none/UFFD-WP markers, swap-like soft entries, device-private and device-exclusive entries, migration entries, normal CPU PTEs, zero pages, and special non-`struct page` mappings. It faults with `hmm_vma_fault()` when requested access cannot be satisfied from current CPU flags.

PMD and PUD handling report transparent huge mappings with valid/write/order flags when possible, handle migration entries by waiting and returning `-EBUSY`, report caller-owned device-private mappings without faulting them back, and fill `HMM_PFN_ERROR` for unsupported or bad entries when no fault was requested. Hugetlb handling locks the huge PTE, computes PFNs across the huge range, and drops the hugetlb VMA lock before faulting to avoid deadlock.

`hmm_vma_walk_test()` rejects VMAs that are not readable or that map I/O/PFNMAP memory. If the caller requested faults for such ranges, it returns `-EFAULT`; otherwise it fills the PFN array with `HMM_PFN_ERROR` and skips the VMA.

For DMA, `hmm_dma_map_alloc()` rejects devices that need sync or are DMA-address-limited, allocates a PFN list, and either reserves IOVA state or allocates a per-entry DMA address list when unmap tracking is needed. `hmm_dma_map_pfn()` converts an HMM PFN to a page and physical address, handles already-mapped entries, supports PCI P2P mappings through host bridge or bus address modes, links/syncs IOVA or maps physical memory, and sets DMA/P2P flags. `hmm_dma_unmap_pfn()` reverses IOVA or physical mappings and clears DMA/P2P bits.

## Dependencies

The file depends on page-table walking, HMM and HMM DMA headers, rmap, swap/softleaf entries, slabs, scheduling, zones, page cache, hugetlb, memremap/device-private pages, MMU interval notifiers, memory hotplug, DMA mapping APIs, DMA IOVA helpers, and PCI P2PDMA. Feature-specific paths are controlled by transparent huge page, PUD huge page, hugetlb, DMA sync, and THP migration configuration.

## Integration Points

Device drivers use `hmm_range_fault()` with an `mmu_interval_notifier` to mirror process address ranges into device page tables while racing safely with invalidations. Device-private memory migration integrates through softleaf/device-private entries and owner matching. The DMA helpers are intended for drivers that need to map HMM PFN arrays for device access while preserving HMM PFN flags. PCI peer-to-peer paths integrate with `pci_p2pdma_map_state()`.

## Risks

- Callers must hold the appropriate `mmap_lock` and use `mmu_interval_check_retry()` semantics; ignoring `-EBUSY` can mirror stale page tables.
- HMM can fault pages only when requested by `default_flags` or per-PFN masked request flags; otherwise holes and unsupported VMAs become zero/error PFNs.
- Write requests against read-only VMAs return `-EPERM`, and unsupported VMAs with requested faults return `-EFAULT`.
- Device-private owner matching is critical; pages owned by another device are faulted or rejected instead of reported as directly usable.
- DMA helpers reject devices that need sync or are address-limited because HMM cannot transfer normal DMA buffer ownership.
- PCI P2PDMA bus-address mappings set `HMM_PFN_DMA_MAPPED` but do not need normal unmap; callers must preserve and clear flags through the provided helper.

## Test/Build Signals

Build with `CONFIG_HMM`, transparent huge page, hugetlb, THP migration, DMA IOVA, DMA sync, and PCI P2PDMA combinations. Runtime signals include successful `hmm_range_fault()` on normal anonymous/file pages, expected restart on migration or invalidation, correct `HMM_PFN_VALID`/`WRITE`/order bits for PTE/PMD/PUD/hugetlb entries, `HMM_PFN_ERROR` for unsupported VMAs without fault requests, `-EPERM` for invalid write fault requests, correct reporting of caller-owned device-private PFNs, successful DMA map/unmap flag transitions, and rejection of devices that require synchronization or limited addressing.
