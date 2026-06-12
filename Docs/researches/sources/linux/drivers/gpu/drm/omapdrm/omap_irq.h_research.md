# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_irq.h

## Purpose
Declares the OMAP DRM interrupt API used by CRTC, modeset, and driver setup code.

## Important APIs/data structures
- Forward declares `struct drm_crtc`, `struct drm_device`, and opaque `struct omap_irq_wait`.
- Declares vblank/framedone control, IRQ install/uninstall, and wait-object creation/wait functions.

## Control flow
No executable control flow is present. The intended sequence is driver IRQ install, optional wait object creation, vblank/framedone toggling around DRM usage, waiting on specific masks, and uninstall during teardown.

## Dependencies
Includes Linux integer types and relies on DRM core types plus OMAP implementation state from the corresponding `.c` file.

## Integration points
Used by OMAP DRM files that need to enable vblank, enable framedone, install the DISPC IRQ handler, or block until a hardware IRQ condition occurs.

## Risks
The wait object is opaque, so correct lifetime depends on using `omap_irq_wait()` exactly once after `omap_irq_wait_init()`. The header does not express ownership or timeout unit details beyond the `unsigned long timeout` argument.

## Test/build signals
Compilation validates consistency between interrupt users and `omap_irq.c`. Runtime validation is through the implementation's vblank/framedone/wait behavior.
