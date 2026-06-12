# Research: sources/linux/drivers/media/v4l2-core/v4l2-dev.c

## Purpose

This file implements the core Video4Linux2 character-device front door. It allocates and releases `struct video_device`, tracks active minors and device-node numbers, provides common file-operation wrappers, computes valid ioctl bitmaps from driver capabilities, registers/unregisters video devices with char device/sysfs/media-controller infrastructure, exposes priority helpers, and initializes the `video4linux` device class.

## Important APIs/Data Structures

- `video_devices[VIDEO_NUM_DEVICES]`, `videodev_lock`, and `devnode_nums[]` track registered devices and allocated node numbers.
- `video_device_alloc()`, `video_device_release()`, and `video_device_release_empty()` are exported allocation/release helpers.
- `video_devdata()` maps an open file's inode minor to its `struct video_device`.
- Priority exports include `v4l2_prio_init()`, `v4l2_prio_change()`, `v4l2_prio_open()`, `v4l2_prio_close()`, `v4l2_prio_max()`, and `v4l2_prio_check()`.
- `v4l2_fops` is the common file-operations table installed on every V4L2 cdev, with wrappers for read, write, open, mmap, ioctl, compat ioctl, release, and poll.
- `determine_valid_ioctls()` constructs `vdev->valid_ioctls` from `vdev->ioctl_ops`, `vfl_type`, direction, capabilities, and driver overrides.
- `__video_register_device()` and `video_unregister_device()` are the main registration lifecycle APIs.
- Media-controller helpers include `video_device_pipeline_start()`, `__video_device_pipeline_start()`, `video_device_pipeline_stop()`, `__video_device_pipeline_stop()`, `video_device_pipeline_alloc_start()`, and `video_device_pipeline()`.

## Control Flow

Module initialization registers the `VIDEO_MAJOR` char-device region and the `video4linux` class. Device registration validates required callbacks and fields, initializes filehandle lists, selects a node name base by VFL type, fills defaults from the parent `v4l2_device`, allocates a node number and minor under `videodev_lock`, computes valid ioctls, creates and adds a cdev, registers a sysfs device, registers media-controller interfaces/entities when applicable, and finally sets `V4L2_FL_REGISTERED` so userspace can open the device.

The common file wrappers all fetch `vdev` through `video_devdata()` and generally reject calls after unregister by checking `video_is_registered()`. `v4l2_open()` serializes with unregister under `videodev_lock`, takes a device reference, calls the driver's open callback, and enforces use of `v4l2_fh`. `v4l2_release()` calls the driver's release callback, serializing with request queueing for request-capable devices, then drops the device reference. The device release callback removes the cdev/minor/node allocation, unregisters media-controller objects, calls the driver's `video_device` release callback, and drops the parent `v4l2_device` reference.

`determine_valid_ioctls()` uses capability and direction booleans to set ioctl bits only when the corresponding driver op or framework-provided control/event behavior exists. Driver-provided `vdev->valid_ioctls` bits invert final availability, allowing overrides.

## Dependencies

The file depends on Linux char-device, sysfs class, device model, debugfs, module, mutex, bitmap, atomic, uaccess, and memory APIs. V4L2 dependencies include `v4l2-common.h`, `v4l2-device.h`, `v4l2-ioctl.h`, and `v4l2-event.h`. Optional integration is controlled by `CONFIG_COMPAT`, `CONFIG_MMU`, `CONFIG_VIDEO_FIXED_MINOR_RANGES`, `CONFIG_VIDEO_ADV_DEBUG`, `CONFIG_DEBUG_FS`, and `CONFIG_MEDIA_CONTROLLER`.

## Integration Points

- Driver-facing registration macros and helpers eventually call `__video_register_device()`.
- `v4l2-ioctl.c` provides the ioctl dispatcher reached through each driver's `unlocked_ioctl` callback and uses `vdev->valid_ioctls`.
- `v4l2-compat-ioctl32.c` is installed as `.compat_ioctl` when compat support is enabled.
- `v4l2-event` is used to wake filehandles on unregister and for poll/event behavior delegated through driver ops.
- Media controller registration creates interface devnodes, entities, and immutable interface links for non-M2M devices.
- Request-aware devices rely on the release path's serialization with `mdev->req_queue_mutex`.

## Risks

Registration and unregister are race-sensitive because open, release, cdev lifetime, sysfs lifetime, media-controller lifetime, and parent `v4l2_device` references overlap. The `V4L2_FL_REGISTERED` bit is the key gate: clearing it must prevent new references while existing users drain. Incorrect valid-ioctl calculation can expose unsupported ioctls or hide supported ones, with compatibility impact across device types. Fixed minor ranges preserve legacy numbering and can fail differently from dynamic minors. Media-controller cleanup must mirror registration paths to avoid stale entities or interface links. The release path assumes drivers always use `v4l2_fh` after open.

## Test/Build Signals

Build signals include V4L2 core compilation with combinations of compat, media controller, debugfs, fixed minor ranges, and nommu support. Runtime signals include registering and unregistering video, VBI, radio, SDR, touch, and subdev nodes; repeated open/release during unregister; ioctl availability checks from `v4l2-compliance`; sysfs `name`, `index`, and `dev_debug` attributes; priority arbitration; media-controller graph inspection; request queue/release race tests; and module init/exit cleanup of class, char region, and debugfs root.
