# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbdev.h

## Purpose
Provides the fbdev emulation interface for i915 display code, with real declarations when `CONFIG_DRM_FBDEV_EMULATION` is enabled and no-op stubs otherwise.

## Important APIs/Data Structures
- Declares `intel_fbdev_driver_fbdev_probe()`, `intel_fbdev_setup()`, `intel_fbdev_framebuffer()`, `intel_fbdev_vma_pointer()`, and `intel_fbdev_get_map()`.
- Defines `INTEL_FBDEV_DRIVER_OPS` so the driver can plug `.fbdev_probe` into DRM driver ops conditionally.
- Forward declares `drm_fb_helper`, `drm_fb_helper_surface_size`, `intel_display`, `intel_fbdev`, `intel_framebuffer`, and `iosys_map`.

## Control Flow
No runtime logic beyond stubs. With fbdev emulation disabled, setup is empty and accessors return `NULL` or do nothing, allowing callers to compile without scattered preprocessor conditionals.

## Dependencies
Depends on Linux types and external structs. The real implementation requires DRM fb helper and i915 framebuffer/VMA types, but the header keeps those as forward declarations.

## Integration Points
Included by the display driver setup and any path needing access to the fbdev framebuffer, pinned VMA, or IOSYS map. The macro is part of the DRM driver ops initialization contract.

## Risks
Stub behavior must stay semantically safe for callers when fbdev emulation is not built. Any new accessor added to the enabled branch needs a matching disabled stub to avoid configuration-specific build failures.

## Test/Build Signals
Both `CONFIG_DRM_FBDEV_EMULATION=y` and `n` builds should compile. Runtime validation exists only in the enabled case through fbdev setup/probe and framebuffer accessors.
