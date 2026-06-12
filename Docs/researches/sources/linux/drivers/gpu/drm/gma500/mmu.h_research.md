# Research: sources/linux/drivers/gpu/drm/gma500/mmu.h

## Purpose
Defines the SGX MMU manager data structures and public API used by GMA500 driver load, GTT/GEM integration, and teardown.

## Important APIs/Data Structures
`struct psb_mmu_driver` owns global locking, flush state, original BIF control state, optional MSVDX invalidation flag, and the default page directory. `struct psb_mmu_pd` represents a GPU page directory with dummy invalid mappings and a 1024-entry software table array. `struct psb_mmu_pt` represents a page table page, mapped pointer, index, and live-entry count.

## Control Flow
The header has no executable flow, but its prototypes define the lifecycle: initialize driver, get/allocate page directories, insert/remove mappings, bind page directories to hardware contexts, flush, free page directories, and finally tear down the driver.

## Dependencies
Relies on kernel synchronization types, atomic types, page types, and `struct drm_device` visibility through included users. Constants used by callers are in `psb_drv.h`.

## Integration Points
Included by `psb_drv.h`, which makes MMU types available throughout the driver. `psb_drv.c` and memory-management code depend on these prototypes.

## Risks
The API exposes raw `struct page **`, PFNs, GPU addresses, tiling stride parameters, and memory type flags; callers must keep alignment and lifetime correct. No ownership annotations describe whether mappings are idempotent.

## Test/Build Signals
Compile success validates signature consistency with `mmu.c`. Runtime validation comes indirectly through driver load/unload and GEM/GTT mapping behavior.
