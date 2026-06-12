# Research: sources/linux/include/media/v4l2-dev.h

## Purpose
`v4l2-dev.h` defines the V4L2 character-device layer for video, VBI, radio, SDR, touch, and subdevice nodes. It provides device-node type and direction enums, file-operation wrappers, priority helpers, the central `struct video_device`, registration/release APIs, driver-data helpers, debugfs access, and media-controller pipeline wrappers.

## Important APIs/Data Structures
`enum vfl_devnode_type` classifies device nodes, and `enum vfl_devnode_direction` distinguishes receive, transmit, and memory-to-memory devices. `enum v4l2_video_device_flags` covers registration state, mandatory `v4l2_fh` use, old crop quirks, and read-only subdevice nodes. `struct v4l2_prio_state` tracks per-priority open counts. `struct v4l2_file_operations` mirrors file operations but lets the V4L2 core add subsystem behavior.

`struct video_device` embeds media-controller fields when enabled, stores the V4L2 file operations, capabilities, sysfs/cdev state, parent `v4l2_device`, optional control handler and vb2 queue, priority state, node identity, file-handle list and lock, debug flags, TV norms, release callback, ioctl ops, valid-ioctl bitmap, and optional serialization mutex.

## Control Flow
A driver allocates or embeds a zeroed `video_device`, fills capabilities, file operations, ioctl operations, parent device, release callback, and optional controls/queue, then calls `video_register_device()` or `video_register_device_no_warn()`. The core assigns minor and node numbers through `__video_register_device()`. Unregistration clears registration state and releases the device through the configured callback. File operations reach back to `video_device` through `video_devdata()` and `video_drvdata()`.

## Dependencies
The header depends on Linux poll, fs, device, cdev, mutex, and `linux/videodev2.h`, plus `media/media-entity.h`. Media pipeline helpers are only declared under `CONFIG_MEDIA_CONTROLLER`.

## Integration Points
`video_device` links the parent `v4l2_device`, `v4l2_ctrl_handler`, `vb2_queue`, `v4l2_ioctl_ops`, `v4l2_fh` list, and media-controller entity. `v4l2_disable_ioctl()` controls the ioctl dispatch surface before registration. Pipeline helpers wrap media-controller pipeline start/stop and pipeline lookup for devices with a single pad.

## Risks
Registration assumes the structure was zeroed and has no stale state. If `video_register_device()` fails, the release callback is not called, so the caller must free resources. `v4l2_disable_ioctl()` must run before registration. New drivers should not set the inverted crop quirk. Static `video_device` instances using `video_device_release_empty()` are explicitly called dubious.

## Test/Build Signals
Build should cover both media-controller and non-media-controller configurations. Runtime signals include successful node registration with expected type/direction, correct `video_is_registered()` state transitions, clean unregistration, valid driver-data retrieval, ioctl disabling before registration, and balanced pipeline start/stop calls when media-controller support is enabled.
