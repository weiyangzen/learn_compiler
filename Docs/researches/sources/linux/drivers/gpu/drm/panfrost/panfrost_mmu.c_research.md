# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_mmu.c

## Purpose
This file implements Panfrost MMU context management, GPU address-space allocation, page-table configuration, BO map/unmap, lazy heap page-fault backing, MMU interrupt handling, and MMU reset/suspend behavior.

## Important APIs/Data Structures
The core structure is `struct panfrost_mmu`, which holds the device, kref, I/O page-table config/ops, DRM MM allocator, current hardware address-space number, refcount for AS users, LRU node, and hardware translation config. Important functions include `panfrost_mmu_ctx_create/get/put()`, `panfrost_mmu_map()`, `panfrost_mmu_unmap()`, `panfrost_mmu_as_get/put()`, `panfrost_mmu_reset()`, `panfrost_mmu_map_fault_addr()`, and threaded IRQ handlers. The file supports both `ARM_MALI_LPAE` and `ARM_64_LPAE_S1` page-table formats.

## Control Flow
MMU context creation chooses page-table format based on compatible quirks and hardware features, initializes a 32 MiB to 4 GiB GPU VA DRM MM range, sets executable-buffer color adjustment, allocates io-pgtable ops, and derives hardware translation registers. BO open allocates a DRM MM node; regular BOs call `panfrost_mmu_map()`, which gets the shmem sg table, maps pages into io-pgtable entries, and flushes active address-space page tables. Job submission calls `panfrost_mmu_as_get()` to allocate or reuse a hardware AS, enabling the MMU registers as needed. MMU IRQs decode faults; heap page faults map one 2 MiB chunk on demand, while unhandled faults log details, mark the AS faulty, and disable that AS until it is reacquired.

## Dependencies
The file depends on DRM Panfrost uAPI, DRM logging, Linux atomics, bitfields, DMA mapping, interrupts, MMIO polling, IOMMU io-pgtable, shmem folios, runtime PM, and Panfrost device/GEM/features/register headers.

## Integration Points
`panfrost_drv.c` creates one MMU context per file. `panfrost_gem.c` allocates VA nodes and calls map/unmap. `panfrost_job.c` obtains and releases hardware address spaces around job execution. `panfrost_device.c` resets and suspends MMU interrupts. Heap BO page faults are tied to GEM heap allocation and shrinker purge behavior.

## Risks
Address-space allocation uses a shared LRU and atomic use counts; incorrect balancing can reclaim an active AS or leak one. Lazy heap fault handling assumes 2 MiB alignment and size multiples. Unhandled faults disable an AS and mask its interrupts until reuse, so recovery depends on later AS acquisition. Page-table flushing is skipped when runtime PM says the GPU is inactive. Executable BO color adjustment is subtle and protects hardware program-counter restrictions.

## Test/Build Signals
Build signals include successful compilation with IOMMU I/O page-table formats and shmem folio APIs. Runtime signals include per-file MMU context creation, regular BO mapping/unmapping, heap BO fault allocation in 2 MiB chunks, clean AS reuse under multiple clients, decoded fault logs for invalid accesses, and reset/suspend masking MMU interrupts without losing recovery.
