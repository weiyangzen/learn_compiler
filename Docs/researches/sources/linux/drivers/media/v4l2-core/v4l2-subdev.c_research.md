# Research: sources/linux/drivers/media/v4l2-core/v4l2-subdev.c

## Purpose
This file implements the V4L2 subdevice core: devnode file operations, subdevice ioctl dispatch, pad-operation wrappers, media-controller link validation, subdevice state allocation, stream routing, stream enable/disable helpers, frame descriptor pass-through, event notification, initialization, cleanup, and privacy LED management.

## Important APIs/Data Structures
Important exported objects and APIs include `v4l2_subdev_fops`, `v4l2_subdev_call_wrappers`, `v4l2_subdev_link_validate()`, `__v4l2_subdev_state_alloc()`, `__v4l2_subdev_init_finalize()`, `v4l2_subdev_cleanup()`, state accessors for format/crop/compose/interval, routing helpers, stream enable/disable helpers, `v4l2_subdev_init()`, `v4l2_subdev_notify_event()`, `v4l2_subdev_is_streaming()`, and privacy LED helpers. The local `struct v4l2_subdev_stream_config` stores per-pad/per-stream format, crop, compose, interval, and enable state.

## Control Flow
When the subdevice API is enabled, `subdev_open()` allocates a file-handle state, initializes V4L2 file-handle tracking, pins the media-device owner when present, and calls internal open hooks. `subdev_do_ioctl_lock()` serializes on the video-device lock, selects TRY or ACTIVE state with `subdev_ioctl_get_state()`, locks state when needed, then dispatches `subdev_do_ioctl()`. The ioctl switch handles controls, events, pad formats, crop/selection conversion, frame intervals, EDID, DV timings, standards, routing, and client capabilities, enforcing read-only devnode restrictions where applicable.

Pad-operation wrappers validate `which`, pad, stream, and state before calling driver pad ops. Media-controller link validation derives stream masks from routing, validates dangling sink streams, retrieves active formats, and calls driver `link_validate` or the default width/height/code/field matcher. State lifecycle allocates legacy pad state or streams state, calls internal `init_state`, and frees routing/config arrays on cleanup. Stream helpers validate source pads, collect found/enabled streams, call modern `.enable_streams()`/`.disable_streams()` or legacy `.s_stream()`, update state, and toggle privacy LEDs.

## Dependencies
The file depends on V4L2 controls, devices, file handles, events, ioctl helpers, media-controller infrastructure, LED class APIs, kernel memory allocation, locks, and optional config gates such as `CONFIG_VIDEO_V4L2_SUBDEV_API`, `CONFIG_MEDIA_CONTROLLER`, `CONFIG_COMPAT`, and `CONFIG_VIDEO_ADV_DEBUG`.

## Integration Points
Subdevice drivers call initialization/finalization helpers and provide ops tables consumed by wrappers and ioctls. Bridge drivers rely on link validation, routing, state accessors, and stream helpers. Userspace reaches this code through subdevice devnodes when the subdevice API is enabled. Privacy LED integration connects camera streaming state to LED class devices named "privacy".

## Risks
This is a high-fanout API layer: changes can affect many drivers. Stream support is gated by an experimental runtime flag, so behavior differs based on both kernel config and client capabilities. State locking must be respected by drivers using accessors. Legacy `.s_stream()` fallback can only model a single aggregate stream per source pad. Routing validation is thorough but still depends on drivers accurately declaring pads and active routes. Privacy LED ownership must be released to avoid hiding LED controls after device removal.

## Test/Build Signals
Build should cover combinations with and without subdevice API, media controller, compat ioctls, advanced debug, and LED class support. Runtime tests should exercise TRY versus ACTIVE state ioctls, read-only subdev nodes, client stream capabilities, route setting and validation failures, link validation across stream masks, stream enable/disable idempotence errors, legacy `.s_stream()` fallback, frame descriptor pass-through, events, and privacy LED acquisition/release.
