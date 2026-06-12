# Research: sources/linux/drivers/gpu/drm/gud/gud_drv.c

## Purpose

This file is the main Generic USB Display DRM driver. It implements USB control transfers, protocol descriptor validation, DRM device allocation, mode config setup, format negotiation, buffer allocation, plane/CRTC initialization, connector discovery, debugfs stats, USB driver registration, disconnect, suspend, and resume.

## Important APIs/Data Structures

- `gud_usb_get()`, `gud_usb_set()`, `gud_usb_get_u8()`, and `gud_usb_set_u8()` are internal protocol helpers used across the GUD driver.
- `gud_probe()` is the USB probe entry point and owns driver bring-up.
- `struct gud_device` from `gud_internal.h` stores DRM objects, protocol flags, transfer buffers, compression state, stats, and locks.
- Internal DRM format descriptors `gud_drm_format_r1` and `gud_drm_format_xrgb1111` represent transfer-only formats not exposed directly to userspace.
- DRM callback tables define CRTC, plane, mode config, file operations, and `struct drm_driver gud_drm_driver`.
- USB driver registration uses `gud_id_table`, `gud_usb_driver`, and `module_usb_driver()`.

## Control Flow

- Probe finds a bulk-out endpoint, reads and validates `GUD_REQ_GET_DESCRIPTOR`, rejects unsupported protocol versions, allocates a managed DRM device, copies flags/compression support, initializes locks/work, and stores interface data.
- The driver sets DMA device support when available, initializes DRM mode config limits from the descriptor, queries device pixel formats, maps GUD formats to DRM fourcc values, chooses optional XRGB8888 emulation, and caps the bulk buffer size at 64 MB.
- Buffer setup allocates a vmalloc bulk buffer, creates an SG table for USB bulk transfer, and allocates LZ4 scratch/compression buffers when the device supports compression.
- Pipeline setup initializes the primary plane, damage clips, optional plane properties, the CRTC, connectors, mode config state, polling, debugfs stats, DRM registration, and generic DRM client setup.
- USB transfer helpers serialize control requests with `ctrl_lock`, use `drm_dev_enter()` for unplug safety, translate protocol status responses to errno, and count errors.
- Disconnect stops polling, unplugs the DRM device, and performs atomic shutdown. Suspend/resume delegate to DRM mode config helper suspend/resume.

## Dependencies

The file depends on Linux USB, vmalloc, scatter-gather, DMA buffer, LZ4, module, and workqueue APIs. DRM dependencies include atomic helpers, GEM shmem helpers, fbdev shmem, damage helpers, debugfs, client setup, mode config, format info, and probe helpers. Protocol definitions come from `<drm/gud.h>`.

## Integration Points

- `gud_connector.c` is called through `gud_get_connectors()` after plane and CRTC creation.
- `gud_pipe.c` supplies CRTC and plane atomic callbacks referenced by the helper tables.
- `gud_internal.h` declares shared transfer helpers and format conversion helpers used by all GUD source files.
- Userspace integrates through the DRM device registered by `drm_dev_register()` and through fbdev client setup.
- USB devices bind by vendor/interface IDs listed in `gud_id_table`.

## Risks

- Protocol descriptors are device-controlled; max dimensions, formats, compression flags, and buffer sizes must remain validated to avoid memory overuse or invalid format exposure.
- `GUD_DISPLAY_FLAG_FULL_UPDATE` is rejected when compression is enabled because the pipe code relies on different update semantics; changing that rule requires transfer-path changes.
- Control transfers may return `-EPIPE` and require a status fetch. Misinterpreting status can convert protocol errors into successful operations.
- Bulk buffer allocation uses vmalloc plus SG table construction; allocation failures or DMA limitations affect probe.
- XRGB8888 emulation exposes a common userspace format while transferring a different device format; changes must stay aligned with `gud_pipe.c` conversion logic.

## Test/Build Signals

- Build signal: `gud.o` links with USB, LZ4, DRM shmem, atomic, and connector symbols.
- Probe signal: a valid GUD gadget logs descriptor information and registers a DRM device with at least one supported format or emulated XRGB8888 path.
- Runtime signal: `/sys/kernel/debug/dri/*/stats` reports buffer size, errors, and compression state; modeset and framebuffer clients can open the DRM device.
- Failure signal: "No supported pixel formats found", protocol version errors, descriptor validation errors, or high `stats_num_errors` indicate device or transport issues.
