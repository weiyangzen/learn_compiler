# Research: sources/linux/include/media/v4l2-ctrls.h

## Purpose
`v4l2-ctrls.h` defines the kernel-side V4L2 control framework API used by drivers, video devices, subdevices, media requests, and ioctl helpers. It centralizes control creation, validation, clustering, locking, events, request binding, and userspace query/get/set translation for standard, custom, menu, string, integer, array, dynamic-array, and compound controls.

## Important APIs/Data Structures
Core structures are `union v4l2_ctrl_ptr`, `struct v4l2_ctrl_ops`, `struct v4l2_ctrl_type_ops`, `struct v4l2_ctrl`, `struct v4l2_ctrl_ref`, `struct v4l2_ctrl_handler`, and `struct v4l2_ctrl_config`. `v4l2_ctrl` stores current/new values, ranges, type metadata, arrays, flags, cluster state, event subscribers, and driver private data. `v4l2_ctrl_handler` owns controls and references inherited controls through sorted lists and hash buckets.

Creation APIs include `v4l2_ctrl_new_custom()`, `v4l2_ctrl_new_std()`, `v4l2_ctrl_new_std_menu()`, `v4l2_ctrl_new_std_menu_items()`, `v4l2_ctrl_new_std_compound()`, and `v4l2_ctrl_new_int_menu()`. Runtime helpers include `v4l2_ctrl_find()`, `v4l2_ctrl_activate()`, `v4l2_ctrl_grab()`, range/dimension modifiers, notify registration, get/set helpers for integer, int64, string, compound, and area controls, and default type-operation helpers.

## Control Flow
Drivers initialize a `v4l2_ctrl_handler`, add controls, optionally add inherited handlers, cluster related controls, and call setup so `s_ctrl` initializes hardware. Userspace control ioctls enter helper functions such as `v4l2_g_ext_ctrls()` or `v4l2_s_ext_ctrls()`, which validate, lock the handler, invoke type validation and driver callbacks, update current/new values, and may emit control events. Request-aware paths find a request-bound handler, apply request controls, and complete request objects with volatile values.

## Dependencies
The header depends on Linux list/mutex primitives, `linux/videodev2.h`, and `media/media-request.h`. It forward-declares `file`, `video_device`, `v4l2_fh`, `v4l2_subdev`, event subscriptions, and fwnode device properties.

## Integration Points
It integrates with `v4l2-ioctl.h` through query/get/set ioctl helper implementations, with `v4l2-event.h` through control event subscription operations, with media requests through `media_request_object`, with fwnode parsing through `v4l2_ctrl_new_fwnode_properties()`, and with subdevices through subdev subscription/log-status helpers.

## Risks
Locking is explicit: helpers without `__` take the handler lock, while `__` variants require the caller to hold it. Calling locking helpers from inside `v4l2_ctrl_ops` can deadlock. Dynamic array dimension changes while pending requests exist are documented as confusing and only lightly tested. Notify callbacks run while the handler lock is held. Driver misuse of flags marked internal can corrupt framework state.

## Test/Build Signals
Build coverage should exercise `CONFIG_LOCKDEP`, request support, compound controls, dynamic arrays, and subdevice API paths. Runtime signals include successful handler initialization without `hdl->error`, correct ioctl query/get/set behavior, generated `V4L2_EVENT_CTRL` notifications on state changes, and request setup/complete behavior for memory-to-memory devices.
