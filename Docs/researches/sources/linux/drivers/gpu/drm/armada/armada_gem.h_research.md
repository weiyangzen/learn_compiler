# Research: sources/linux/drivers/gpu/drm/armada/armada_gem.h

## Purpose
Declares Armada GEM object state and GEM helper functions shared by the driver, framebuffer, fbdev, CRTC cursor, and PRIME paths.

## Important APIs/Data Structures
- `struct armada_gem_object` embeds `struct drm_gem_object` and tracks CPU mapping, physical/device address, mapped flag, linear/page/import backing, and update callback.
- `drm_to_armada_gem()` converts a DRM GEM object to the Armada wrapper.
- Declares object free, linear backing, CPU mapping, private allocation, dumb creation, PRIME export/import, and import mapping helpers.
- `armada_gem_object_lookup()` wraps `drm_gem_object_lookup()` and converts the result.

## Control Flow
The header itself has only inline lookup conversion. Runtime flows are implemented in `armada_gem.c` and consumed by framebuffer creation, fbdev setup, and cursor paths.

## Dependencies
- DRM GEM core types.
- DMA-buf and mode-create structures are supplied by including translation units.

## Integration Points
- `armada_fb.c` uses lookup and import mapping before framebuffer creation.
- `armada_fbdev.c` uses private allocation, linear backing, and mapping for fbdev memory.
- `armada_crtc.c` uses lookup and update callbacks for hardware cursor reload.
- `armada_drv.c` exposes dumb create and PRIME functions through DRM driver ops.

## Risks
- The object can represent several backing modes; callers must check `mapped`, `addr`, `linear`, `page`, and `sgt` according to their needs.
- The update callback is generic but currently cursor-oriented; misuse could create unexpected side effects from pwrite.
- Lookup returns a referenced object that callers must release.

## Test/Build Signals
- Build catches function signature drift between header and implementation.
- Runtime failures appear as bad framebuffer backing checks, cursor upload failures, PRIME import rejection, or leaked GEM references.
