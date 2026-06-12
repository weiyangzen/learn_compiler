# Research: sources/linux/drivers/gpu/drm/gud/gud_internal.h

## Purpose

This header defines shared internal state and helper interfaces for the GUD DRM driver. It connects the USB/probe code, connector code, and pipe/flush code around one `struct gud_device`, protocol transfer helpers, fourcc conversion helpers, display-mode conversion helpers, and cross-file function declarations.

## Important APIs/Data Structures

- `struct gud_device` embeds the DRM device, primary plane, CRTC, flush work item, protocol flags, XRGB8888 emulation format, supported property IDs, bulk transfer buffer and SG table, compression buffers, stats, control lock, damage lock, queued framebuffer, damage rectangle, flush-failure flag, and shadow buffer.
- `to_gud_device()` and `gud_to_usb_device()` convert DRM and GUD state to containing device objects.
- USB helper declarations expose `gud_usb_get()`, `gud_usb_set()`, `gud_usb_get_u8()`, and `gud_usb_set_u8()`.
- Cross-file declarations expose damage/flush, CRTC, plane, connector-property, and connector-discovery functions.
- Internal transfer-only fourcc values `GUD_DRM_FORMAT_R1` and `GUD_DRM_FORMAT_XRGB1111` plus `gud_from_fourcc()` and `gud_to_fourcc()` map DRM formats to GUD protocol pixel formats.
- `gud_from_display_mode()` and `gud_to_display_mode()` convert between DRM display modes and little-endian GUD protocol mode structs.

## Control Flow

This file has inline conversion flow only. Format helpers switch on fourcc/protocol values and return zero for unsupported mappings. Display-mode helpers copy timing fields, handle preferred-mode flags, convert endian representation, set DRM mode type, and derive the DRM mode name.

## Dependencies

The header depends on Linux list, mutex, scatterlist, USB, workqueue, DRM modes, DRM fourcc, and GUD UAPI protocol definitions. It assumes source files include the broader DRM helper headers needed for callback implementations.

## Integration Points

- `gud_drv.c` owns allocation and initialization of `struct gud_device` and uses the format helpers during probe.
- `gud_connector.c` uses mode conversion helpers for gadget-provided modes and calls shared USB helpers.
- `gud_pipe.c` uses device fields for compression, bulk transfer, queued damage, stats, and format conversion decisions.
- All GUD source files include this header to share function prototypes and avoid exposing these internals outside the driver.

## Risks

- `struct gud_device` centralizes state touched by USB control paths, atomic modeset paths, and workqueues. Locking comments on `ctrl_lock` and `damage_lock` must remain accurate.
- Format mapping returns zero for unsupported values; callers must validate zero before sending state to the gadget.
- Display-mode conversion masks user flags and preserves only protocol-supported bits, so adding new mode flags requires explicit updates.
- The internal fourcc values are not standard UAPI formats; they must stay hidden from userspace-facing format lists.

## Test/Build Signals

- Build signal: all three GUD objects compile against the shared prototypes and `struct gud_device` fields.
- Runtime signal: protocol modes convert to named DRM modes, selected formats round-trip between GUD values and DRM fourcc values, and queued flush state is protected without lockdep reports.
