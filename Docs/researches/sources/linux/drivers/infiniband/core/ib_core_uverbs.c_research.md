# Research: sources/linux/drivers/infiniband/core/ib_core_uverbs.c

## Purpose

`ib_core_uverbs.c` provides core helpers for RDMA userspace verbs mmap handling. It manages mmap offset entries, tracks active VMAs that map device IO memory, supports hot-unplug disassociation by keeping mappings discoverable, handles dmabuf revocation for mmap entries, and resolves an `ib_device` from uverbs user data.

## Important APIs/Data Structures

- `rdma_umap_priv_init()` attaches an `rdma_umap_priv` to a VMA and links it into `ufile->umaps`.
- `rdma_user_mmap_io()` validates and maps IO PFNs into userspace with `io_remap_pfn_range()`.
- `rdma_user_mmap_entry_insert_range()` and `rdma_user_mmap_entry_insert()` allocate unique page offsets in `ucontext->mmap_xa`.
- `rdma_user_mmap_entry_get_pgoff()` and `rdma_user_mmap_entry_get()` retrieve mmap entries and take references.
- `rdma_user_mmap_entry_put()` drops references; `rdma_user_mmap_entry_remove()` marks entries as driver-removed and waits for associated dmabuf invalidations.
- `rdma_udata_to_dev()` maps an `ib_udata` bundle to the active `ib_device`.
- Key objects include `struct rdma_user_mmap_entry`, `struct rdma_umap_priv`, `struct ib_ucontext`, `struct ib_uverbs_file`, and `struct ib_uverbs_dmabuf_file`.

## Control Flow

Drivers first allocate and initialize an `rdma_user_mmap_entry`, then insert it into the context xarray with a unique page-offset range. The insert path holds `ufile->umap_lock` and `ucontext->mmap_xa` while searching for a free contiguous range and inserting the same entry pointer into every page slot. The first slot becomes `entry->start_pgoff`.

When userspace calls mmap, the uverbs mmap path can retrieve the entry by VMA page offset. `rdma_user_mmap_entry_get()` additionally checks that the mapping is shared and exactly matches the entry length. Drivers can then call `rdma_user_mmap_io()` to validate the VMA, allocate `rdma_umap_priv`, set page protections, map the PFN range, and link the VMA to the uverbs file's active mmap list.

When a driver removes an entry, `rdma_user_mmap_entry_remove()` sets `driver_removed` under the mmap xarray lock so new lookups fail. It then walks associated dmabufs under `dmabufs_lock`, marks each revoked, invalidates dma-buf mappings, waits for reservation bookkeeping, releases references, and finally drops the entry reference. Actual xarray erasure and provider `ops.mmap_free()` are delayed until the kref reaches zero.

## Dependencies

The implementation depends on Linux xarray, VMA and PFN remap APIs, dma-buf and dma-resv APIs, kref, mutexes, completions, and SRCU lockdep assertions. It includes local uverbs and core private headers and imports the `DMA_BUF` namespace.

## Integration Points

- RDMA drivers use the mmap-entry APIs to expose device memory or driver-defined mmap regions to userspace through uverbs.
- Uverbs file teardown and device disassociation rely on `rdma_umap_priv` entries in `ufile->umaps`.
- Provider optional operation `ops.mmap_free` is invoked when an entry finally leaves the xarray and has no users.
- `rdma_udata_to_dev()` integrates syscall attribute bundles with provider methods that need the active device during uverbs command handling.

## Risks

- `rdma_user_mmap_io()` must be called only under the uverbs mmap/disassociation locking context; the function asserts the `disassociate_srcu`.
- The xarray stores the same entry pointer across a range, so `start_pgoff` validation is required to reject interior offsets as entry starts.
- Removing an entry prevents new mmaps but existing mappings persist until all VMA references close.
- The insert path returns `-ENOMEM` for several range-search failures, including exhaustion or overflow, so diagnostics may need context.
- Dmabuf revocation waits can block until mappings are invalidated and bookkeeping usage drains.

## Test/Build Signals

- Build requires uverbs, xarray, dma-buf, and dma-resv support.
- Tests should cover valid and invalid VMA flags, size mismatch, pgoff lookup of entry starts versus interior pages, range insertion collisions, removal while VMAs still exist, and dmabuf revocation.
- Hot-unplug or disassociation tests should verify that active IO mappings are tracked and can be zapped safely.
