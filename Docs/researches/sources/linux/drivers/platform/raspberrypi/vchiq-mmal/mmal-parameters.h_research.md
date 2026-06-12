# Research: sources/linux/drivers/platform/raspberrypi/vchiq-mmal/mmal-parameters.h

## Purpose
`mmal-parameters.h` defines MMAL parameter IDs and parameter payload structures used to configure common, camera, video, display, and related multimedia behavior. It is a catalog of protocol constants used with MMAL port parameter get/set messages.

## Important APIs and Data Structures
- Parameter group macros assign high bits for common, camera, video, audio, clock, and Miracast groups.
- `enum mmal_parameter_common_type`, `enum mmal_parameter_camera_type`, and `enum mmal_parameter_video_type` allocate sequential IDs inside those groups.
- Camera controls include exposure, metering, AWB, image effects, flicker avoidance, FPS ranges, camera config, AWB gains, and camera info structures.
- Video controls include rate control, profile, level, intra-refresh-related IDs, bitrate, quantizer, H.264-specific settings, and inline header controls.
- Display controls include `struct vchiq_mmal_rect`, `struct mmal_parameter_displayregion`, transform/mode/set enums, and alpha/layer/copy-protection fields.
- Fixed-size camera discovery data is represented by `struct mmal_parameter_camera_info` and nested camera/flash entries.

## Control Flow
This header has no executable flow. In use, a client selects a parameter ID from these enums, prepares a matching payload structure or scalar value, then calls the MMAL VCHIQ parameter set/get path. The target VideoCore component interprets the ID and payload size according to this contract.

## Dependencies
- Includes `<linux/math.h>` for fractional numeric types such as `struct s32_fract`.
- Depends on common kernel fixed-width integer types.
- Is consumed by MMAL client code and by `mmal-vchiq.c` indirectly through parameter message payloads.

## Integration Points
- Parameter IDs are passed to `vchiq_mmal_port_parameter_set()` and `vchiq_mmal_port_parameter_get()` in `mmal-vchiq.h`/`.c`.
- Display and camera structures integrate with the MMAL port format/configuration protocol rather than Linux V4L2 structures directly.
- Values must match VideoCore firmware expectations, so enum ordering is an external protocol contract.

## Risks
- Enum value drift would silently change parameter IDs.
- Payload structure mismatch or wrong `value_size` can produce VideoCore-side failure, truncation, or misconfiguration.
- Some comments mark parameters as unused or tied to referenced MMAL types not defined here, so callers need the correct companion payload shape.
- Fixed maximum camera/flash/string counts may truncate firmware-reported data if assumptions change.

## Test and Build Signals
- Building MMAL camera/V4L2 code validates that dependent parameter names and structures are visible.
- Runtime validation comes from successful MMAL parameter set/get calls for camera and video controls.
- No local compile-time assertions in this file validate enum numeric compatibility, so firmware interaction is the strongest signal.
