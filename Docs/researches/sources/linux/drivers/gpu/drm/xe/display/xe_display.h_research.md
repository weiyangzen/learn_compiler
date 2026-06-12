# Research: sources/linux/drivers/gpu/drm/xe/display/xe_display.h

## Purpose
This header declares the Xe display lifecycle, IRQ, and power-management entry points used by the rest of the Xe driver.

## Important APIs/data structures
- Driver setup declarations include `xe_display_driver_probe_defer()` and `xe_display_driver_set_hooks()`.
- Probe/init declarations include `xe_display_probe()`, `xe_display_init_early()`, `xe_display_init()`, `xe_display_register()`, and `xe_display_unregister()`.
- IRQ declarations include handler, enable, reset, and postinstall helpers.
- PM declarations cover system suspend/shutdown, late suspend/shutdown, early resume, resume, runtime suspend, runtime suspend late, and runtime resume.

## Control flow
The header has no executable control flow. It exposes the sequence implemented in `xe_display.c`: probe, early init, init, register, IRQ handling, PM transitions, and unregister.

## Dependencies
It includes `xe_device.h` and forward-declares `struct drm_driver`. Callers must provide PCI and DRM types as needed by included headers.

## Integration points
Xe core device setup, DRM driver registration, interrupt installation, and PCI/runtime PM code include this header to call display integration hooks.

## Risks
The declarations expose many lifecycle stages whose ordering matters. Calling PM or IRQ functions before `xe_display_probe()` or after unregister must still rely on implementation guards.

## Test/build signals
Build coverage is the Xe core compiling against all display declarations. Runtime validation comes from the lifecycle sequence in the implementation completing without display state misuse.
