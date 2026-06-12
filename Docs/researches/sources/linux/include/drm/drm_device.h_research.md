# Research: sources/linux/include/drm/drm_device.h

## Purpose
`drm_device.h` defines `struct drm_device`, the central per-card DRM object. It aggregates driver identity, character-device minors, userspace client lists, vblank/event state, mode configuration, GEM naming/mmap state, fbdev emulation, VRAM manager linkage, debugfs root, DMA-device routing, and hot-unplug status.

## Important APIs/Data Structures
`struct drm_wedge_task_info` carries pid and command name for wedged-device reporting. `enum switch_power_state` models switcheroo power states. `struct drm_device` contains a kref, parent device, optional DMA device, managed-resource list, `drm_driver`, primary/render/accel minors, master state, driver feature mask, open-file and client lists, vblank locks and arrays, event lock/list, CRTC count, `drm_mode_config`, GEM object-name lock/IDR, VMA offset manager, optional VRAM manager, switcheroo power state, fb helper, and debugfs root. APIs include `drm_dev_set_dma_dev()` and inline `drm_dev_dma_dev()`.

## Control Flow
Drivers allocate and initialize a DRM device through APIs declared in `drm_drv.h`, then register it so userspace can open minors. Runtime file opens populate `filelist`, vblank events use the vblank/event locks and lists, KMS objects live under `mode_config`, and GEM handles use object-name and VMA managers. DMA import/export code calls `drm_dev_dma_dev()` to choose `dma_dev` if present, otherwise `dev`.

## Dependencies
The header includes Linux list, kref, mutex, IDR, scheduler, optional mount, and `drm_mode_config.h`. It forward-declares driver, minor, master, vblank, VMA, VRAM, fb helper, inode, PCI, and PCI controller types.

## Integration Points
It is referenced by almost every DRM subsystem: driver registration, file handling, KMS, vblank, GEM, fbdev emulation, debugfs, dma-buf import, VRAM helpers, switcheroo, and device wedging recovery.

## Risks
The structure has many locks with distinct scopes; mixing `master_mutex`, `filelist_mutex`, `clientlist_mutex`, vblank locks, event lock, and GEM locks incorrectly risks races or deadlocks. Hot-unplug requires `drm_dev_enter()`/`drm_dev_exit()` patterns rather than bare `unplugged` checks. `dma_dev` must be set correctly for devices that cannot DMA themselves.

## Test/Build Signals
Build signals include include-cycle correctness for this hub header. Runtime signals include successful minor registration, client open/close accounting, vblank event delivery, dma-buf import on devices with alternate DMA controllers, fbdev helper setup, debugfs root creation, and hot-unplug tests.
