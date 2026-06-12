# Research: sources/linux/include/linux/aperture.h

## Purpose
This header declares framebuffer aperture ownership helpers used by graphics drivers to remove or acquire conflicting devices that occupy the same memory range.

## Important APIs and Data Structures
When `CONFIG_APERTURE_HELPERS` is enabled, the API includes `devm_aperture_acquire_for_platform_device()`, `aperture_remove_conflicting_devices()`, `__aperture_remove_legacy_vga_devices()`, and `aperture_remove_conflicting_pci_devices()`. Disabled-config stubs return zero. `aperture_remove_all_conflicting_devices()` is an inline wrapper that removes conflicts across the full resource-size range.

## Control Flow
Callers request ownership of a platform or PCI aperture before binding a real graphics driver. In enabled builds, helper implementations remove conflicting framebuffer devices. In disabled builds, all helpers are no-ops that report success.

## Dependencies
The header includes `linux/types.h` and forward declares `struct pci_dev` and `struct platform_device`. It depends on resource-size types and on graphics/framebuffer conflict-management implementations behind `CONFIG_APERTURE_HELPERS`.

## Integration Points
Integration is primarily with DRM, fbdev handoff, simple framebuffer drivers, platform display drivers, and PCI graphics drivers that must displace firmware or legacy VGA framebuffers.

## Risks
No-op stubs can hide missing aperture cleanup in configurations without helper support. Removing all conflicting devices is broad and should be used only by drivers whose framebuffer can be anywhere in memory. Incorrect base/size pairs can leave conflicts active or remove unrelated devices.

## Test and Build Signals
Build signals include graphics drivers compiling with and without `CONFIG_APERTURE_HELPERS`. Runtime signals include clean handoff from firmware framebuffers, no double-mapped display apertures, and successful probe of DRM or platform display drivers after conflict removal.
