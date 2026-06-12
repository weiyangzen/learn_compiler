# Research: sources/linux/drivers/hid/hid-wiimote-core.c

## Purpose
This file is the core HID transport and protocol engine for Nintendo Wii Remote, Wii Remote Plus, Balance Board, and Wii U Pro Controller devices. It queues output reports, sends synchronous protocol commands, detects device and extension types, loads the proper Wiimote modules, parses incoming report modes, and exposes sysfs controls for device and extension state.

## Important APIs/Data Structures
- Output path: `wiimote_queue`, `wiimote_queue_worker`, and `wiimote_hid_send()` serialize output reports through a bounded ring of `struct wiimote_buf`.
- Protocol requests: `wiiproto_req_rumble`, `wiiproto_req_leds`, `wiiproto_req_drm`, `wiiproto_req_status`, `wiiproto_req_accel`, `wiiproto_req_ir1`, `wiiproto_req_ir2`, `wiiproto_req_rmem`, and `wiimote_cmd_write/read`.
- Detection helpers initialize and read extension and Motion Plus register spaces: `wiimote_cmd_init_ext`, `wiimote_cmd_read_ext`, `wiimote_cmd_init_mp`, `wiimote_cmd_map_mp`, `wiimote_cmd_read_mp`, and `wiimote_cmd_read_mp_mapped`.
- Module routing uses `wiimote_devtype_mods[]`, `wiimod_table[]`, and `wiimod_ext_table[]` from the Wiimote module layer.
- Report parsing is table-driven through `struct wiiproto_handler handlers[]`, mapping protocol report IDs and payload sizes to handler functions.

## Control Flow
On probe, the driver disables initial report fetching, allocates `struct wiimote_data`, parses HID, starts HIDRAW-only hardware, opens the device, creates `extension` and `devtype` sysfs attributes, initializes debugfs support, and schedules asynchronous device detection. The init worker first detects the base device type by status report, extension ID, device name, and VID/PID, then loads modules for that type. Later hotplug checks poll or inspect extension/Motion Plus state, unload or load extension modules, map Motion Plus pass-through when requested, update active flags, and refresh the data reporting mode.

For outgoing traffic, request helpers construct Wii protocol reports and queue them; synchronous reads/writes set a pending command under `state.lock`, send a report, then wait on `state.ready`. For incoming traffic, `.raw_event` selects a matching handler by report ID and size, locks state, and decodes keys, accelerometer, IR, extension, Motion Plus, status, data-read, or return packets. Handlers forward decoded byte ranges to the active module callbacks and complete pending synchronous commands when matching replies arrive.

## Dependencies
- Includes HID, input, completion, mutex, spinlock, and module infrastructure plus `hid-wiimote.h`.
- Depends on device IDs from `hid-ids.h`.
- Consumes module operation tables implemented in `hid-wiimote-modules.c` and optional debug hooks implemented in `hid-wiimote-debug.c`.
- Depends on the low-level HID driver supporting output reports for command transmission.

## Integration Points
- Binds Bluetooth Nintendo Wii Remote HID IDs and exposes raw HID through `HID_CONNECT_HIDRAW`.
- Drives input, LED, power-supply, force-feedback, IR, accelerometer, extension, and Motion Plus devices through module callbacks.
- Exposes sysfs `extension` and `devtype`; writing `scan` to `extension` schedules redetection.
- Coordinates with debugfs for EEPROM and DRM inspection when debugfs is enabled.

## Risks
- The state machine mixes spinlocks, completions, timers, workqueues, and HID callbacks; lock ordering or missed completion paths can cause command timeouts or hotplug stalls.
- Report-mode selection has hardware-specific limitations around IR, accelerometer, extension width, Motion Plus pass-through, and Balance Board quirks.
- Extension and Motion Plus hotplug detection relies on register IDs and status-bit heuristics; unexpected third-party devices can be classified as unknown or leave stale flags.
- The output queue drops reports when full and aborts pending synchronous commands, so bursts can surface as `-EIO` to higher layers.

## Test/Build Signals
- Build signal: the file must link with Wiimote module tables, debug hooks, HID APIs, and exported request prototypes from the header.
- Runtime signal: probe logs should report detected device type and extension type, and sysfs `devtype`/`extension` should reflect state.
- Behavioral signal: synchronous register reads should complete within the one-second command timeout; hotplugging extensions or Motion Plus should trigger module load/unload and DRM updates.
- Input signal: incoming report IDs in `handlers[]` should produce key, accelerometer, IR, extension, or gyro events without "Unhandled report" warnings for supported modes.
