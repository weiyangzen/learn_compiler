# Research: sources/linux/drivers/staging/media/atomisp/pci/mmu/isp_mmu.c

## Purpose
Implements generic ISP MMU two-level page-table management for mapping host physical memory into ISP virtual address space.

## Important APIs/Data Structures
Public APIs are `isp_mmu_map()`, `isp_mmu_unmap()`, `isp_mmu_init()`, and `isp_mmu_exit()`. Internal helpers allocate/free page tables, translate PTEs through `isp_mmu_client` callbacks, map/unmap L1/L2 entries, maintain `l2_pgt_refcount`, and emit detailed error logs.

## Control Flow
Mapping locks `pt_mutex`, lazily allocates L1, allocates L2 tables as needed, rejects remapping valid L2 PTEs, fills PTEs page by page, and unwinds partial mappings on error. Unmapping locks, walks L1/L2 ranges, clears PTEs, decrements L2 refcounts, and frees empty L2 tables. Exit frees all valid L2 tables then L1.

## Dependencies
Uses Linux page allocation, GFP_DMA32, x86 cache attribute changes, mutexes, AtomISP logging, and `mmu/isp_mmu.h` callbacks.

## Integration Points
Used by AtomISP memory management to expose buffers/page tables to the ISP MMU hardware.

## Risks
Physical page tables are allocated below 2GB for 32-bit-capable devices; allocation failure returns `-ENOMEM`. Unmap loops log invalid PTEs but continue. Cacheability changes are x86-specific. Refcount correctness is critical for freeing L2 tables.

## Test/Build Signals
Build validates platform MMU callbacks. Runtime should test map/unmap, remap rejection, partial failure cleanup, TLB flush integration, and driver init validation.
