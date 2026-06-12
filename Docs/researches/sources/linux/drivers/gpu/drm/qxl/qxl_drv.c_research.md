# Research: sources/linux/drivers/gpu/drm/qxl/qxl_drv.c

## Purpose
This file is the PCI and DRM driver entry point for QXL. It matches QXL PCI devices, initializes and registers the DRM device, exposes ioctls and file operations, and implements suspend, resume, freeze, thaw, restore, remove, and shutdown flows.

## Important APIs/data structures
- `pciidlist` matches Red Hat/QEMU QXL display devices.
- Module parameters `modeset` and `num_heads` control modeset policy and `qxl_num_crtc`.
- `qxl_pci_probe()`, `qxl_pci_remove()`, and `qxl_pci_shutdown()` are PCI lifecycle callbacks.
- `qxl_drm_freeze()` and `qxl_drm_resume()` coordinate PM state with mode config and device memory.
- `qxl_ioctls[]` maps DRM QXL ioctls to handlers in `qxl_ioctl.c`.
- `qxl_driver` defines feature flags, callbacks, GEM mmap/open/close/free hooks, dumb buffer creation, PRIME helpers, and debugfs init.

## Control flow
Probe rejects devices older than revision 4, allocates `qxl_device`, enables PCI, removes aperture conflicts, optionally claims VGA legacy I/O, initializes the device, initializes modeset, starts polling, registers DRM, and starts clients. Removal unregisters DRM and performs atomic shutdown; final device cleanup is triggered by the DRM release callback.

## Dependencies
The file depends on PCI, VGA arbitration, aperture cleanup, DRM client setup, DRM atomic PM helpers, GEM TTM helpers, fbdev TTM support, PRIME helpers, and QXL subsystem functions declared in `qxl_drv.h`.

## Integration points
It binds all QXL components into one `drm_driver`. Probe calls `qxl_device_init()` and `qxl_modeset_init()`, while release calls `qxl_modeset_fini()` and `qxl_device_fini()`. The ioctl table exposes allocation, mapping, execbuffer, update area, getparam, client capability, and surface allocation to userspace.

## Risks
The source comment notes that cleanup ordering between `qxl_pci_remove()` and `qxl_drm_release()` is nontrivial. Freeze loops wait for command and release rings to become idle. Revision-dependent VGA handling and client monitor support make old virtual devices a compatibility risk.

## Test/build signals
Expected signals include successful PCI probe for supported revisions, DRM registration, created client setup, working suspend/resume with memslot reinitialization, ioctl dispatch, and module metadata for `qxl`.
