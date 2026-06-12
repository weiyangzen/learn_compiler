# Research: sources/linux/drivers/media/v4l2-core/v4l2-device.c

## Purpose
This file provides the core `struct v4l2_device` registration and sub-device lifecycle helpers for V4L2 bridge drivers. It initializes a V4L2 device, connects it to an optional Linux `struct device`, manages sub-device membership, creates optional sub-device character nodes, and tears the graph down in the correct order.

## Important APIs/data structures
- `v4l2_device_register()` initializes `subdevs`, `lock`, priority state, and kref state, attaches the parent device, assigns a default device name, and stores the V4L2 device in driver data if unused.
- `v4l2_device_put()` releases a `struct v4l2_device` through its kref and optional `release` callback.
- `v4l2_device_set_name()` assigns instance-numbered names from a shared atomic counter.
- `v4l2_device_disconnect()` and `v4l2_device_unregister()` detach the parent device and unregister all known sub-devices.
- `__v4l2_device_register_subdev()` binds a `struct v4l2_subdev` to a V4L2 device, merges control handlers, optionally registers a media entity, invokes internal registration callbacks, and links the subdev into `v4l2_dev->subdevs`.
- `__v4l2_device_register_subdev_nodes()` creates `/dev/v4l-subdev*` style nodes for subdevs with `V4L2_SUBDEV_FL_HAS_DEVNODE`.
- `v4l2_device_unregister_subdev()` removes one subdev from the list, calls unregistration callbacks, unregisters media entities, and releases or unregisters the subdev node.

The key structures are `struct v4l2_device`, `struct v4l2_subdev`, `struct video_device`, and media-controller `struct media_entity` state when `CONFIG_MEDIA_CONTROLLER` is enabled.

## Control flow
Device registration first prepares list and locking state, takes a parent device reference if present, and generates a name if one was not supplied. Sub-device registration validates ownership, pins the sub-device module unless it belongs to the same parent driver, adds sub-device controls into the parent control handler, registers the media entity if the parent has an `mdev`, runs `internal_ops->registered()`, then appends the sub-device under `v4l2_dev->lock`.

Sub-device node registration scans the already registered `subdevs` list. Each subdev needing a node gets a freshly allocated `video_device`, V4L2 subdev file operations, the subdev control handler, optional read-only flag, and a media interface link. If a later node registration fails, the cleanup path unregisters nodes that were already assigned.

Unregistration reverses the relationship: list removal under the V4L2 device spinlock, optional `internal_ops->unregistered()`, media entity unregister, and then either `video_unregister_device(sd->devnode)` or direct subdev release. Full device unregister iterates all subdevs and additionally unregisters I2C or SPI subdev clients when their flags identify such buses.

## Dependencies
This file depends on kernel device reference helpers, module reference counting, V4L2 controls, V4L2 subdev core, video-device registration, and optional media-controller entity registration/linking. It calls bus-specific helpers such as `v4l2_i2c_subdev_unregister()` and `v4l2_spi_subdev_unregister()`, so it integrates with both V4L2 core and bus helper files.

## Integration points
Bridge drivers call `v4l2_device_register()` during probe, register sensor/tuner/codec subdevices with `__v4l2_device_register_subdev()` or wrappers, optionally call subdev-node registration, and call `v4l2_device_unregister()` during remove. Sub-device drivers participate through `struct v4l2_subdev_internal_ops` callbacks and control handlers. Media-controller users rely on this file to attach subdev entities to the parent media device and to create immutable entity-to-interface links.

## Risks
Reference ownership is subtle: module references, parent device references, `sd->devnode`, `sd->v4l2_dev`, and media entities must stay synchronized across all failure paths. `v4l2_device_register()` calls `get_device(dev)` before the `dev == NULL` branch; in a normal kernel this is safe because `get_device(NULL)` returns NULL, but consumers still need to provide a pre-filled name when no parent device exists. Subdev node cleanup relies on the scan order and stops when it sees the first subdev without `devnode`, so unusual partial states could leave later nodes alone if ordering assumptions are violated.

## Test/build signals
Build coverage requires V4L2 core headers, optional media-controller configuration, and bus helper availability for I2C/SPI unregister paths. Runtime signals include successful bridge probe, media entity registration, subdev node creation, clean device removal, and no module-reference leaks on failed subdev registration. Useful targeted tests are probe/remove cycles with subdevs that have controls, media entities, and `V4L2_SUBDEV_FL_HAS_DEVNODE` set.
