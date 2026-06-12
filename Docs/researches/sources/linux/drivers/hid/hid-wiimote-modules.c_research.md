# Research: sources/linux/drivers/hid/hid-wiimote-modules.c

## Purpose
This file implements the modular input, LED, battery, force-feedback, IR, accelerometer, extension, and Motion Plus devices used by the Wiimote core. Each module presents one hardware function through Linux input, LED, or power-supply APIs and provides callbacks that parse the corresponding Wii protocol payloads.

## Important APIs/Data Structures
- `struct wiimod_ops` instances define probe/remove callbacks and input decoders for each module.
- Core modules include keys, rumble, battery, four LEDs, accelerometer, IR camera, built-in Motion Plus marker, and no-Motion-Plus marker.
- Extension modules include Nunchuk, Classic Controller, Balance Board, Wii U Pro Controller, drums, guitar, and turntable.
- `wiimod_mp` implements the Motion Plus gyro input device.
- Exported tables `wiimod_table[]` and `wiimod_ext_table[]` are consumed by `hid-wiimote-core.c` to load modules by detected device or extension type.

## Control Flow
The Wiimote core calls each selected module's `probe()` during device or extension setup, then routes decoded report fragments into `in_keys`, `in_accel`, `in_ir`, `in_ext`, or `in_mp`. Open and close callbacks on input devices set `WIIPROTO_FLAG_EXT_USED`, `WIIPROTO_FLAG_MP_USED`, `WIIPROTO_FLAG_ACCEL`, or IR flags, request a new data reporting mode, and sometimes schedule hotplug redetection. Remove callbacks unregister input devices, remove sysfs files, cancel rumble work, and turn rumble off when needed.

Payload decoders unpack device-specific bitfields into Linux events. Core keys report shared remote buttons. Accelerometer and Motion Plus decoders convert packed sensor values to ABS axes. IR decoders report four tracked points. Extension decoders report sticks, triggers, buttons, weights, drums pressures, guitar controls, turntable controls, and Pro Controller sticks/buttons. Calibration sysfs attributes read Balance Board calibration data from extension memory and allow Pro Controller stick calibration reset or manual override.

## Dependencies
- Uses Linux input, LED class, power-supply, force-feedback, workqueue, spinlock, and device-attribute APIs through declarations visible in `hid-wiimote.h`.
- Relies on Wiimote core request helpers such as `wiiproto_req_drm`, `wiiproto_req_rumble`, `wiiproto_req_leds`, `wiiproto_req_status`, `wiiproto_req_accel`, and `wiimote_cmd_read/write`.
- Depends on the exact extension byte layouts supplied by the core report handlers.

## Integration Points
- `wiimote_modules_load()` uses `WIIMOD_FLAG_INPUT` to decide whether to allocate a shared base input device before module probing.
- The battery module exposes a power-supply object backed by status requests and cached battery bytes.
- LED modules expose four LED class devices whose brightness maps to Wiimote LED bits.
- Extension modules register separate input devices through `wdata->extension.input`, and Motion Plus registers `wdata->mp`.
- Sysfs attributes `bboard_calib` and `pro_calib` extend device control and diagnostics for calibration-sensitive devices.

## Risks
- Many decoders are bitfield parsers with alternate layouts when Motion Plus is active; a stale flag or wrong report mode can shift every control.
- Input open/close callbacks affect protocol state globally, so multiple consumers can cause repeated DRM changes and hotplug scheduling.
- Calibration paths depend on synchronous reads from device memory and minimal validation; bad calibration values can distort reported weights or stick centers.
- Rumble updates are deferred through work to avoid input-lock deadlocks, so rapid effect changes are coalesced and only the last cached state may be sent.

## Test/Build Signals
- Build signal: all module tables must match the enums in `hid-wiimote.h`, and enabled kernel subsystems must provide input, LED, power-supply, and FF helpers.
- Runtime signal: detected devices should register the expected input, LED, battery, IR, accelerometer, extension, and Motion Plus devices.
- Behavioral signal: opening accelerometer, IR, extension, or Motion Plus input nodes should trigger DRM changes and produce matching ABS/key events.
- Calibration signal: Balance Board and Pro Controller sysfs attributes should read/write expected formatted calibration values without command timeouts.
