# Research: sources/linux/drivers/gpu/drm/xe/xe_mmio_gem.h

## Purpose
`xe_mmio_gem.h` declares the small public API for wrapping a physical MMIO range in a DRM GEM object that userspace can mmap.

## Important APIs/Data Structures
The header keeps `struct xe_mmio_gem` opaque and declares `xe_mmio_gem_create()`, `xe_mmio_gem_mmap_offset()`, and `xe_mmio_gem_destroy()`. Creation takes an Xe device, DRM file, physical address, and size.

## Control Flow
Users create a GEM wrapper, query its fake mmap offset, pass that offset to userspace through another interface, and destroy the wrapper when the region is no longer needed.

## Dependencies
Only `<linux/types.h>` is included. The header forward-declares `drm_file`, `xe_device`, and the opaque MMIO GEM type.

## Integration Points
This API is meant for code that has already decided an MMIO range is safe to expose and needs DRM mmap infrastructure to deliver it.

## Risks
The header does not encode safety policy; misuse is possible if callers expose sensitive registers or unaligned regions. Lifetime of the returned object must match userspace mmap availability.

## Test/Build Signals
Compilation validates that callers include the right DRM and Xe definitions. Runtime behavior is implemented and testable through `xe_mmio_gem.c`.
