# Research: sources/linux/drivers/video/aperture.c

## Purpose
This file implements graphics aperture ownership and handoff helpers. It lets generic firmware framebuffer drivers claim framebuffer memory ranges and lets native graphics drivers remove conflicting owners before taking over the same display memory.

## Important APIs and Data Structures
`struct aperture_range` records an owning device, physical base, size, list node, and detach callback. The global `apertures` list is protected by `apertures_lock`. Exported APIs include `devm_aperture_acquire_for_platform_device`, `aperture_remove_conflicting_devices`, `__aperture_remove_legacy_vga_devices`, and `aperture_remove_conflicting_pci_devices`.

## Control Flow
A generic platform framebuffer driver calls `devm_aperture_acquire_for_platform_device`, which rejects overlapping ranges, allocates an aperture record, and registers a devres release action. A native driver calls a remove-conflicting helper during probe. That disables future sysfb registration, scans registered apertures for overlap, removes matching records, and invokes their detach callback. Platform apertures detach by unregistering the platform device. PCI conflict removal scans memory BARs and, for the VGA default device, also removes legacy VGA framebuffer and text console ownership.

## Dependencies
The implementation depends on device-managed allocation, platform devices, PCI resources, sysfb disablement, VGA arbitration, legacy VGA constants, list management, and mutexes.

## Integration Points
It is used by DRM/fbdev/native display drivers before hardware initialization and by sysfb/firmware framebuffer drivers when claiming boot-time framebuffer memory. `aperture_remove_conflicting_pci_devices` bridges PCI BAR discovery to generic aperture detachment and legacy VGA removal.

## Risks
The helper assumes detached platform devices support hot-unplug and will not touch framebuffer registers or memory afterward. Range arithmetic uses `base + size`; callers must pass sane resource sizes. Unregistering devices while holding `apertures_lock` invokes detach callbacks under the mutex, so callback behavior must stay narrow. Incorrect sysfb disablement can either block valid generic framebuffer setup or allow late conflicts.

## Test and Build Signals
Build requires `CONFIG_APERTURE_HELPERS`. Runtime signals include successful native DRM takeover from EFI/VESA/simple framebuffer, correct `-EBUSY` on overlapping acquire, no stale aperture list entries after devres release, and successful removal of VGA console paths for primary PCI graphics devices.
