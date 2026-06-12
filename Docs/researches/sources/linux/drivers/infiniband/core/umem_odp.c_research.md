# Research: sources/linux/drivers/infiniband/core/umem_odp.c

## Purpose

This file implements on-demand paging `ib_umem` support for RDMA memory registrations. Instead of long-term pinning an entire user range at registration time, it records the owning mm, installs an MMU interval notifier, allocates HMM DMA metadata, maps pages during faults, and unmaps dirty DMA pages during invalidation or release.

## Important APIs/Data Structures

- `struct ib_umem_odp` wraps an `ib_umem` with ODP-specific state: page shift, implicit-child status, HMM DMA map, MMU interval notifier, process TGID, mapped-page count, and `umem_mutex`.
- `ib_umem_odp_get()` creates an explicit ODP umem for a concrete user virtual range.
- `ib_umem_odp_alloc_implicit()` creates a parent implicit ODP umem that holds process identity and access flags but no VA range or page list.
- `ib_umem_odp_alloc_child()` creates a ranged child under an implicit parent and registers a notifier for that child.
- `ib_umem_odp_map_dma_and_lock()` faults and DMA maps pages in a requested range and returns with `umem_mutex` held on success.
- `ib_umem_odp_unmap_dma_pages()` unmaps DMA PFNs, marks writable pages dirty, clears HMM flags, and decrements mapped-page accounting.

## Control Flow

- Initialization sets `umem.is_odp`, initializes `umem_mutex`, aligns the requested range to `page_shift`, overflow-checks the range, allocates either a virtual-DMA PFN list or an HMM DMA map, and inserts an MMU interval notifier.
- Explicit ODP allocation requires `IB_ACCESS_ON_DEMAND`, selects normal or hugepage page size based on access flags and configuration, stores the current mm and TGID, and calls the common initializer.
- Implicit ODP allocation rejects hugetlb access, creates a parent with no notifier range, and is later used as a template for child ODP umems.
- Child allocation copies device, writable flag, mm, and TGID from the implicit root, temporarily takes an mm reference with `mmget_not_zero()`, registers the notifier, and drops the active mm reference after setup.
- Mapping validates that the requested range lies within the umem, finds the owning task and mm, prepares an `hmm_range`, optionally requests page faults and write access, retries `hmm_range_fault()` while the notifier is busy, then locks `umem_mutex` and verifies the notifier sequence.
- On a stable sequence, it scans returned PFNs, verifies expected validity for faulted ranges, rejects unexpectedly small page orders for the configured ODP page size, and returns the number of DMA-page entries while keeping the mutex held for caller page-table updates.
- Release unmaps remaining DMA pages under `umem_mutex`, removes the notifier, frees HMM or PFN-list storage, drops the TGID pid, and frees the object.

## Dependencies

- MM/HMM APIs: `hmm_range_fault`, `hmm_dma_map_alloc`, `hmm_dma_map_free`, `hmm_dma_unmap_pfn`, `hmm_pfn_to_map_order`, `hmm_pfn_to_page`, and HMM PFN flags.
- MMU interval notifier APIs provide invalidation sequencing and range registration.
- Process/mm references use `get_task_pid`, `get_pid_task`, `mmget_not_zero`, `mmput_async`, and `put_pid`.
- RDMA helpers such as `ib_uses_virt_dma`, `ib_umem_start`, `ib_umem_end`, and ODP declarations come from RDMA headers and `uverbs.h`.

## Integration Points

- RDMA drivers use these helpers when access flags include `IB_ACCESS_ON_DEMAND`, then pair successful `ib_umem_odp_map_dma_and_lock()` calls with hardware page-table programming and a later mutex unlock.
- Driver-supplied `mmu_interval_notifier_ops` receive invalidations and are expected to call `ib_umem_odp_unmap_dma_pages()` while serialized with `umem_mutex`.
- `ib_umem_find_best_pgsz()` in `umem.c` recognizes ODP umems and returns the ODP page size if supported by the hardware bitmap.
- Implicit ODP roots support devices that create child mappings lazily for subranges.

## Risks

- Successful `ib_umem_odp_map_dma_and_lock()` intentionally returns with `umem_mutex` held. Callers must always unlock it after updating hardware, including on their own downstream failures.
- The mapping path races MMU invalidation and must honor `mmu_interval_read_retry()`; skipping the retry can install stale DMA mappings.
- Process lifetime is decoupled from mm lifetime. The code handles missing tasks or dead mms, but callers should expect `-EINVAL` after process exit.
- Hugepage and normal-page ordering must match `page_shift`; accepting smaller mappings than expected would corrupt driver page-table assumptions.
- Dirty handling relies on unmap seeing write PFN flags and setting the compound head page dirty under `umem_mutex`.

## Test/Build Signals

- Build signal: ODP depends on HMM, interval tree/notifier, and hugetlb configuration symbols resolving cleanly.
- Runtime signal: ODP MR registration should not pin the whole range up front; page faults should call `ib_umem_odp_map_dma_and_lock()` and increase mapped-page state only for touched pages.
- Invalidation signal: unmapping or `munmap()` of a registered range should trigger notifier-driven DMA unmap and dirty marking for writable pages.
- Error-path signal: out-of-range faults, dead owning mm, busy HMM timeout, unsupported hugepage combinations, and notifier insertion failure should return errors without leaked pid or HMM allocations.
