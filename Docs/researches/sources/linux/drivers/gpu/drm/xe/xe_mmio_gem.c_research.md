# Research: sources/linux/drivers/gpu/drm/xe/xe_mmio_gem.c

## Purpose
`xe_mmio_gem.c` exposes selected page-aligned MMIO physical ranges to userspace through private DRM GEM objects with fake mmap offsets.

## Important APIs/Data Structures
The private `struct xe_mmio_gem` embeds a `drm_gem_object` and stores the physical MMIO base address. Public APIs are `xe_mmio_gem_create()`, `xe_mmio_gem_mmap_offset()`, and `xe_mmio_gem_destroy()`. GEM funcs provide `.free`, `.mmap`, and VM `.fault` operations.

## Control Flow
Creation validates page alignment, allocates the object, initializes a private GEM object, creates an mmap offset, and allows the calling DRM file to map it. `mmap` rejects size mismatches and non-shared mappings, marks the VMA as noncached IO/PFNMAP/nonexpand/nodump/noncopy/noreserve, then defers PFN insertion to the fault handler. The fault handler maps each page of the physical range; if the DRM device is gone, it maps a zeroed dummy page instead of raising SIGBUS.

## Dependencies
The implementation depends on DRM GEM, DRM VMA node permissions, DRM device enter/exit hot-unplug protection, Linux VM PFN insertion, page allocation, and Xe device types.

## Integration Points
Other Xe code can create these objects when a vetted MMIO region must be exposed to userspace, hand out the fake offset, and later destroy the GEM object. Userspace observes it through normal DRM mmap mechanics rather than a Xe-specific mapping path.

## Risks
The file explicitly warns that exposing MMIO has security and stability implications. Callers must only expose nonsensitive registers. The region must be page-aligned in both BAR offset and size. Hot-unplug recovery maps dummy pages, so userspace must not assume continued hardware access after device removal.

## Test/Build Signals
Build requires DRM GEM and MM support. Test signals should include mmap length and sharing validation, hot-unplug or `drm_dev_enter()` failure behavior, and PFN mapping of multi-page ranges.
