# Research: sources/linux/include/media/v4l2-subdev.h

## Purpose
This header defines the in-kernel V4L2 sub-device abstraction used by bridge drivers, sensors, tuners, decoders, encoders, IR blocks, and media-controller graph entities. It collects subdev callback families, state containers, routing helpers, event/device-node integration, and call wrappers that let the V4L2 core and drivers interact with heterogeneous media components through one contract.

## Important APIs and Data Structures
The central type is `struct v4l2_subdev`, which embeds media entity state, operation tables, flags, owner/module data, control handler pointers, privacy hooks, and optional active state. The operation families are `v4l2_subdev_core_ops`, `tuner_ops`, `audio_ops`, `video_ops`, `vbi_ops`, `sensor_ops`, `ir_ops`, and `pad_ops`; `struct v4l2_subdev_ops` groups them. Pad and stream state is represented by `struct v4l2_subdev_state`, `v4l2_subdev_pad_config`, `v4l2_subdev_krouting`, and stream accessor helpers such as `v4l2_subdev_state_get_format()`, `v4l2_subdev_set_routing()`, and `v4l2_subdev_state_xlate_streams()`. Driver-facing lifecycle helpers include `v4l2_subdev_init()`, `v4l2_subdev_init_finalize()`, `v4l2_subdev_cleanup()`, `v4l2_subdev_enable_streams()`, and `v4l2_subdev_disable_streams()`.

## Control Flow
A driver initializes `struct v4l2_subdev` with operation tables, optional internal ops, flags, entity pads, controls, and private data. If centralized active state or streams are used, it finalizes initialization before registration and later cleans up. Runtime calls normally enter through `v4l2_subdev_call()` or the state-aware wrappers, which check operation presence and dispatch to the right callback. Media-controller validation uses link validation helpers, while streaming either uses per-stream pad ops or falls back to legacy `s_stream()` for simple single-source-pad subdevs.

## Dependencies
The header depends on Linux type definitions, V4L2 uAPI subdev structures, media entities, async subdev registration, V4L2 file handles, controls/events, media-bus formats, fwnode endpoints, mutex/lockdep state, and configuration symbols such as `CONFIG_MEDIA_CONTROLLER`, `CONFIG_VIDEO_V4L2_SUBDEV_API`, `CONFIG_COMPAT`, and `CONFIG_VIDEO_ADV_DEBUG`.

## Integration Points
It is the bridge between component drivers and the V4L2/media controller core. Video nodes, async notifiers, pipeline graph validation, sensor drivers, receiver/transmitter drivers, event delivery, and control handlers all meet through this API. `media_entity_to_v4l2_subdev()` and `vdev_to_v4l2_subdev()` connect generic media or video objects back to subdevs.

## Risks
The API has many optional callbacks, so callers must tolerate missing operations and drivers must set flags consistently with implemented callbacks. Stream-aware routing requires correct active-state allocation, locking, source-pad validation, and non-overlapping route constraints. Legacy callbacks such as `s_power()` and `s_stream()` coexist with newer pre-stream and per-stream helpers, creating compatibility paths that can hide unsupported multi-pad cases.

## Test and Build Signals
Build coverage is strongest with media controller and V4L2 subdev API options enabled. Useful runtime signals include successful subdev registration/unregistration, valid media graph link validation, correct TRY versus ACTIVE state behavior, per-stream enable/disable error returns for invalid masks, event delivery through subdev device nodes, and clean lockdep behavior around state locking.
