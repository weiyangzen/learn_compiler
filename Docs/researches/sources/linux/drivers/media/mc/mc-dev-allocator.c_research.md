# Research: sources/linux/drivers/media/mc/mc-dev-allocator.c

## Purpose
This file implements a shared, refcounted media-device allocator for USB media devices. It lets multiple USB interface drivers for the same physical device share one `media_device` and release it only after the final user drops its reference.

## Important APIs/Data Structures
- `struct media_device_instance` embeds `struct media_device`, owner module, list node, and `kref`.
- Global `media_device_list` and `media_device_lock` track allocated instances by parent `struct device`.
- `media_device_usb_allocate()` returns an existing or new media device for a USB device.
- `media_device_delete()` drops the module reference and the kref, releasing the instance on the final put.

## Control Flow
Allocation takes the global lock, searches for an existing instance with the same USB device pointer, increments its kref and owner module reference if found, or allocates a new instance and initializes the kref/list. If the embedded `media_device` has not yet been initialized, USB media-device metadata is filled with `__media_device_usb_init()`. Deletion releases owner module references when needed and calls `kref_put()`. Final release unregisters and cleans up the media device, removes it from the global list, and frees the instance.

## Dependencies
- USB device model and module reference management.
- Media device core registration/cleanup helpers from `media-device.h`.
- Kref and global mutex serialization.

## Integration Points
- USB media interface drivers can coordinate around one media graph for composite devices.
- The allocator bridges media-controller lifetime with USB device lifetime and module ownership.

## Risks
- Correct module reference pairing depends on callers passing the right owner and module name.
- Matching is by `struct device *`, so misuse with a different device object would create a separate media graph.
- Final release performs unregister/cleanup under the global allocator lock; callers must avoid lock inversions with media registration paths.

## Test/Build Signals
- Build only when the media-controller Makefile includes this file under USB-enabled configurations.
- Runtime tests should allocate the same USB device from multiple clients, verify a single media device is shared, then delete in varied order and check final cleanup.
