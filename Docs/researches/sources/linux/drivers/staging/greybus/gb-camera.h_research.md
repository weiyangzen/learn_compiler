# Research: sources/linux/drivers/staging/greybus/gb-camera.h

## Purpose
`gb-camera.h` defines the host-facing Greybus camera module interface. It lets the Greybus camera protocol driver register a camera module and expose capabilities, stream configuration, capture, and flush operations to a host camera driver.

## Important APIs/Data Structures
- `struct gb_camera_stream` describes negotiated stream width, height, media bus pixel code, CSI virtual channel, data types, and max frame size.
- `struct gb_camera_csi_params` returns CSI lane count and clock frequency.
- `struct gb_camera_ops` defines callbacks for capabilities, stream configuration, capture, and flush.
- `struct gb_camera_module` binds private data, ops, interface id, kref, release callback, and global list entry.
- `gb_camera_call()` safely calls an operation and returns `-ENODEV` or `-ENOIOCTLCMD` when unavailable.
- `gb_camera_register()` and `gb_camera_unregister()` are the module lifecycle API.

## Control Flow
The header contains no implementation flow. Its callback documentation defines the expected transaction flow: capabilities discovery, optional test stream negotiation, applied configuration with CSI parameters, capture request submission, and flush.

## Dependencies
It includes `<linux/v4l2-mediabus.h>` and depends on kernel `kref` and `list_head` types through included kernel context.

## Integration Points
- `camera.c` implements these ops and registers `struct gb_camera_module`.
- Host camera code outside this file set is expected to locate registered modules and use `gb_camera_call()`.
- Uses V4L2 media bus pixel codes as the host-side image format vocabulary.

## Risks
- The `gb_camera_call()` macro assumes `f->ops` is valid when `f` is non-NULL.
- The configure contract allows the module to adjust stream counts and parameters; callers must size arrays correctly and honor `GB_CAMERA_OUT_FLAG_ADJUSTED`.
- Capture request ids must be unique and monotonic, but enforcement is left to callers/implementation.

## Test/Build Signals
- Compile coverage should verify V4L2 media bus enum names used here remain available.
- API tests should exercise missing callbacks, adjusted stream negotiation, and flush result propagation through `gb_camera_call()`.
