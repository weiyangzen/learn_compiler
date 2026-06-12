# Research: sources/linux/drivers/staging/media/ipu3/ipu3-mmu.c

## Purpose

`ipu3-mmu.c` implements the IPU3-specific two-level page-table manager and TLB/control register handling. It maps CPU physical pages or scatterlists into the IPU3 device IOVA aperture used by CSS firmware and DMA engines.

## Important APIs/Data Structures

- `struct imgu_mmu` is the private MMU state: device/register base, spinlock, dummy page/table, L2 table pointer array, L1 table, and public `struct imgu_mmu_info` geometry.
- `imgu_mmu_init()` allocates dummy entries, page tables, writes the L1 table physical address to hardware, invalidates the TLB, clears the CIO gate halt, and returns geometry.
- `imgu_mmu_exit()` halts memory access, invalidates TLB, and frees all page-table resources.
- `imgu_mmu_map()` maps aligned physical memory into aligned IOVA pages.
- `imgu_mmu_map_sg()` maps a scatterlist and unwinds partial mappings on failure.
- `imgu_mmu_unmap()` resets mapped PTEs back to the dummy page entry.
- `imgu_mmu_suspend()` and `imgu_mmu_resume()` halt/resume external memory access and restore the L1 table register.

## Control Flow

Initialization first halts the CIO gate so hardware cannot access incomplete tables. It allocates a dummy page, a dummy L2 page table filled with the dummy page PTE, an array of CPU pointers for real L2 tables, and an L1 table filled with the dummy L2 table PTE. It then writes the L1 physical page number to `REG_L1_PHYS`, invalidates the TLB, clears halt, and publishes the aperture.

Mapping validates alignment, lazily allocates the required L2 table for each L1 index, rejects remapping non-dummy entries with `-EBUSY`, writes PTEs, and invalidates TLB when hardware is powered. Unmapping walks page by page until the requested size is unmapped or an unmapped/dummy entry is reached.

Scatterlist mapping iterates entries, page-aligns the last entry if needed, calls `imgu_mmu_map()` per segment, and unmaps already-mapped bytes on error.

## Dependencies

This file depends on kernel DMA, PM runtime, polling, vmalloc, page allocation, scatterlist, and x86 memory attribute APIs. It exposes only `struct imgu_mmu_info` from `ipu3-mmu.h` while keeping real page-table state private.

Hardware register access uses IPU3 MMU/CIO gate registers relative to the supplied MMIO base.

## Integration Points

`ipu3-dmamap.c` calls `imgu_mmu_map()`, `imgu_mmu_map_sg()`, and `imgu_mmu_unmap()` after allocating IOVA ranges. CSS power management and device runtime PM affect whether TLB invalidation is issued immediately through `pm_runtime_get_if_in_use()`.

The aperture returned by `imgu_mmu_init()` is used to initialize the IOVA domain in `imgu_dmamap_init()`.

## Risks

The hardware lacks a valid bit, so dummy-page mappings are the invalid-entry mechanism. Any code that writes an incorrect dummy PTE or frees dummy resources too early can turn invalid accesses into writes to unintended memory.

Page tables are marked uncached with `set_memory_uc()` and restored to write-back on free; failure to maintain this property could create stale PTE visibility to hardware. The code lazily allocates L2 tables but does not free individual empty L2 tables until full MMU teardown.

Mapping and unmapping are page-granular and require `IPU3_PAGE_SIZE` alignment. Partial or unaligned callers receive errors or short unmaps. TLB invalidation occurs only if runtime PM says the device is in use; resume explicitly restores and invalidates tables.

## Test/Build Signals

Build coverage should include architecture support for `set_memory_uc()`/`set_memory_wb()`. Runtime signals include successful MMU init/resume, no CIO gate halt timeout, successful map/unmap under DMA allocation, correct `-EINVAL` on unaligned inputs, correct `-EBUSY` on double mapping, and no device faults from stale translations during repeated streaming.
