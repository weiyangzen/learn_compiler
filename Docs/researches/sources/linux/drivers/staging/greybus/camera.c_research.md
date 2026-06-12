# Research: sources/linux/drivers/staging/greybus/camera.c

## Purpose
`camera.c` implements the Greybus Camera protocol driver. It manages a camera management CPort, creates an offloaded camera data connection for CSI traffic, exposes camera operations through `gb-camera.h`, and provides debugfs entries for protocol-level testing.

## Important APIs/Data Structures
- `struct gb_camera` owns the bundle, management connection, optional data connection, data CPort id, mutex, state, debugfs buffers, and registered `gb_camera_module`.
- `struct gb_camera_stream_config` is the file-local Greybus stream representation.
- `struct gb_camera_fmt_info` maps Greybus image format ids to V4L2 media bus codes and bits-per-pixel.
- Core operations: `gb_camera_capabilities()`, `gb_camera_configure_streams()`, `gb_camera_capture()`, and `gb_camera_flush()`.
- Host-facing ops are published through `gb_cam_ops`.
- Debugfs operations expose `capabilities`, `configure_streams`, `capture`, and `flush`.

## Control Flow
Probe requires exactly two CPorts: `GREYBUS_PROTOCOL_CAMERA_MGMT` and `GREYBUS_PROTOCOL_CAMERA_DATA`. It creates/enables the management connection, initializes debugfs, registers a `gb_camera_module`, stores bundle driver data, and drops runtime PM. Capabilities and stream configuration run under the camera mutex and bundle runtime PM. Stream configuration sends requested streams to the module, validates response padding and stream count, maps returned stream details, and if the response is applied rather than test/adjusted, tears down any old data connection before creating an offloaded data connection for CSI. Data setup enables the offloaded connection, switches UniPro to high speed, programs APB CSI transmit settings, and records CSI lane/frequency parameters. Capture and flush send direct management operations. Disconnect reacquires runtime PM, cleans up debugfs and connections, then unregisters the camera module.

## Dependencies
- Greybus core, APB/SVC helpers, runtime PM, debugfs, vmalloc, user-copy, and operation APIs.
- Camera host API from `gb-camera.h`.
- Protocol constants from `greybus_protocols.h` and Greybus protocol structs from `<linux/greybus.h>`.
- V4L2 media bus pixel codes.

## Integration Points
- Registers as Greybus driver `camera` for `GREYBUS_CLASS_CAMERA`.
- Registers a `gb_camera_module` for host camera code through `gb_camera_register()`.
- Creates debugfs directory `camera-<interface>.<bundle>` under the Greybus debugfs root.
- Uses an offloaded data connection with `GB_CONNECTION_FLAG_NO_FLOWCTRL | GB_CONNECTION_FLAG_CDSI1` and APB CSI control requests.

## Risks
- CSI setup contains hardware-specific assumptions: CDSI1, four data lanes, fixed clock margin/clamp, and APB CSI request layout.
- Format conversion falls back to the first format when no mapping is found in host-facing conversions, which can mask unsupported format requests.
- Applied stream configuration holds an extra runtime PM reference until streams are unconfigured.
- Cleanup disables/destroys a data connection directly instead of fully calling `gb_camera_teardown_data_connection()`, so CSI transmitter/power-mode teardown depends on prior state transitions.
- Debugfs parsing uses semicolon-delimited text and fixed per-operation buffers, making it useful for testing but not robust as a general ABI.

## Test/Build Signals
- Build requires Greybus camera protocol structs, APB/SVC helpers, and V4L2 media bus definitions.
- Runtime tests should cover probe CPort validation, capabilities short responses, test-only and adjusted stream configs, data connection setup/teardown, capture/flush, metadata events, debugfs operations, runtime suspend/resume, and disconnect while configured.
