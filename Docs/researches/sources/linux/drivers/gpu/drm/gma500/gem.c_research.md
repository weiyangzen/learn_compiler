# Research: sources/linux/drivers/gpu/drm/gma500/gem.c

## Purpose
This file implements GMA500 GEM object allocation, pinning into the GTT/MMU, dumb-buffer creation, mmap fault handling, stolen-memory setup, and GEM memory resume handling.

## Important APIs/Data Structures
Public APIs are `psb_gem_create()`, `psb_gem_pin()`, `psb_gem_unpin()`, `psb_gem_dumb_create()`, `psb_gem_mm_init()`, `psb_gem_mm_fini()`, and `psb_gem_mm_resume()`. `struct psb_gem_object` extends `drm_gem_object` with a GTT resource, offset, pin count, stolen flag, mmap flag, and page array. `psb_gem_object_funcs` provides GEM free and VM ops.

## Control Flow
Object creation reserves a GTT resource from stolen or system-backed ranges, marks stolen objects as already in the GART, and initializes either private or normal GEM storage. Pinning locks the reservation, gets backing pages for non-stolen objects, marks them write-combining, inserts them into the GTT and psb MMU, stores the page array, and increments `in_gart`. Unpin decrements and, when the count reaches zero for non-stolen objects, removes MMU/GTT mappings, restores write-back caching, and releases pages. mmap faults pin once per mapping, calculate the page offset, and insert either stolen PFNs or system page PFNs.

## Dependencies
Depends on DRM GEM core, DRM VMA manager behavior, Linux page cache helpers, x86 page caching APIs, psb GTT functions, psb MMU functions, PCI stolen memory base register `PSB_BSM`, and driver-private mutexes/resources.

## Integration Points
`fbdev.c` allocates stolen GEM objects for console framebuffers. `gma_display.c` pins GEM objects for scanout and cursors. `gtt.c` provides resource allocation and PTE updates. The driver GEM dumb-create hook uses `psb_gem_dumb_create()`.

## Risks
mmap pins objects for the lifetime of the mapping and does not support eviction/repacking. Pin/unpin rely on reservation locking but also interact with a separate mmap mutex in the fault path. Resume repopulates resources by walking `gtt_mem->child` and container-casting resources to GEM objects, which couples GEM layout to resource-tree ownership. Stolen-size calculations depend on firmware-provided BSM/GTT addresses.

## Test/Build Signals
Test dumb-buffer create/map/destroy, fbdev stolen allocation, page-flip pin/unpin balance, cursor buffers, mmap faults on stolen and non-stolen objects, suspend/resume repopulation of pinned resources, and error unwinding after GTT allocation failures.
