# Research: sources/linux/drivers/media/mc/mc-device.c

## Purpose
This file implements the media-controller device core: userspace ioctls, media device registration, entity registration, topology enumeration, request allocation entry points, sysfs/debugfs integration, and PCI/USB media-device initialization helpers.

## Important APIs/Data Structures
- `media_device_fops` backs `/dev/media*` operations through the media devnode layer.
- `ioctl_info[]` maps media ioctls to handlers and graph-mutex requirements.
- Entity registration APIs include `media_device_register_entity()` and `media_device_unregister_entity()`.
- Device lifetime APIs include `media_device_init()`, `media_device_cleanup()`, `__media_device_register()`, and `media_device_unregister()`.
- Bus helpers `media_device_pci_init()` and `__media_device_usb_init()` fill model, bus info, serial, and revision fields.

## Control Flow
Userspace opens `/dev/media*` through the devnode layer and issues ioctls. The ioctl dispatcher validates command numbers, copies arguments, optionally locks `graph_mutex`, calls the selected handler, and copies results back. Topology handlers enumerate entities, interfaces, pads, and links from media-device lists. Registration initializes lists, mutexes, IDs, and devnode state, registers the character device, creates the `model` sysfs attribute, and optionally creates debugfs request state. Unregistration blocks new opens, removes entities/interfaces/notifiers under `graph_mutex`, removes sysfs/debugfs state, unregisters the devnode, and clears `mdev->devnode`.

## Dependencies
- Media devnode, entity, and request APIs.
- Linux IDA, compat ioctl support, user-copy helpers, sysfs, debugfs, PCI, USB, and version metadata.
- Driver-provided `media_device_ops` for link notifications and request validation/queueing.

## Integration Points
- Exposes the stable media-controller userspace ABI: device info, legacy entity/link enumeration, v2 topology, link setup, and request allocation.
- Drivers register entities and notifiers here so they appear in `/dev/media*` topology.
- Request allocation delegates to `media_request_alloc()` only when request ops are present.
- PCI/USB media drivers use helper initializers to produce consistent bus metadata.

## Risks
- Ioctl handlers touch userspace pointers and graph lists; missing graph locking or bad copy sizing would be ABI-visible.
- Legacy entity-type compatibility is preserved for old media-ctl behavior, so function mapping changes can break old tooling.
- Request allocation is only valid when both `req_validate` and `req_queue` exist; partial ops must fail.
- Unregistration must prevent open/unregister races by preparing the devnode before graph teardown.

## Test/Build Signals
- Build with `CONFIG_MEDIA_CONTROLLER`; compat coverage requires `CONFIG_COMPAT`.
- Userspace tests should run `MEDIA_IOC_DEVICE_INFO`, entity/link enumeration, `MEDIA_IOC_G_TOPOLOGY`, link setup, and request allocation on drivers that support requests.
- Registration tests should add/remove entities and verify topology version changes, sysfs `model`, and debugfs request counters when enabled.
