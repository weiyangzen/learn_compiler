# Research: sources/linux/include/media/v4l2-device.h

## Purpose
`v4l2-device.h` defines the aggregate V4L2 device object used by bridge and parent drivers to own subdevices, device-level controls, priority state, media-device linkage, notifications, and lifetime references. It also provides helper macros for iterating subdevices and calling subdevice operations by group or mask.

## Important APIs/Data Structures
`struct v4l2_device` stores the parent `struct device`, optional `media_device`, subdevice list, spinlock, unique name, notification callback, optional control handler, priority state, reference count, and release callback. Reference helpers are `v4l2_device_get()` and `v4l2_device_put()`.

Registration and lifecycle APIs include `v4l2_device_register()`, `v4l2_device_set_name()`, `v4l2_device_disconnect()`, `v4l2_device_unregister()`, `v4l2_device_register_subdev()`, `__v4l2_device_register_subdev()`, `v4l2_device_unregister_subdev()`, and subdevice node registration helpers. Operation dispatch macros include `v4l2_device_call_all()`, `v4l2_device_call_until_err()`, mask variants, and `v4l2_device_has_op()` helpers.

## Control Flow
Drivers register a `v4l2_device` against a parent device or pre-fill its name for parentless devices. Subdevices are registered into the `subdevs` list and held by module references. Optional subdevice device nodes can be registered normally or read-only. Bridge code can broadcast operations to all subdevices, to a `grp_id`, or to a group mask; the “until_err” variants stop on errors other than `-ENOIOCTLCMD`.

## Dependencies
This header includes `media/media-device.h`, `media/v4l2-subdev.h`, and `media/v4l2-dev.h`, and forward-declares `v4l2_ctrl_handler`. It relies on list traversal, spinlocks, `kref`, and subdevice operation tables.

## Integration Points
It is the parent-side counterpart to `struct video_device`, and it connects V4L2 device state to media-controller request support through `v4l2_device_supports_requests()`. Subdevices can notify the parent through `v4l2_subdev_notify()`. The call macros are integration hooks for sensor, tuner, decoder, and bridge-driver coordination.

## Risks
Subdevices must not be added or deleted while the call macros walk the list. Group IDs and group masks are bridge-driver conventions, so inconsistent assignment can silently skip operations. `v4l2_device_disconnect()` intentionally nulls the parent device pointer, which callers must tolerate after USB-style disconnect. Request support only reports true if the media device and request queue operation are present.

## Test/Build Signals
Build should cover `CONFIG_VIDEO_V4L2_SUBDEV_API` on and off because subdevice-node helpers become no-ops when disabled. Runtime signals include unique device naming, correct parent `driver_data`, balanced subdevice registration/unregistration, expected operation broadcast behavior, and correct request-support detection when `media_device.ops->req_queue` is present.
