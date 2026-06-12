# Research: sources/linux/drivers/hid/hid-lenovo-go.c

## Purpose
This driver supports Lenovo Legion Go series gamepads, including Go 2 XInput/DInput/dual-DInput/FPS interfaces. It routes normal gameplay HID reports to the input stack while using endpoint `0x83` as a configuration channel for MCU, dongle, left/right controller, touchpad, FPS mode, calibration, rumble, OS mode, and RGB LED sysfs controls.

## Important APIs/Data Structures
- Global `struct hid_go_cfg drvdata` caches the configuration HID device, command completion, mutex, delayed setup work, LED pointer, version fields, feature states, rumble/calibration states, FPS DPI, OS mode, touchpad vibration, and RGB profile state.
- `struct command_report` is the 64-byte protocol packet with report ID, command ID, command, sub-command, device type, and payload.
- Command identifiers are split across `enum command_id`, `enum mcu_command_index`, `enum dev_type`, version/feature/motor/calibration/RGB/device-status enums, and `FEATURE_OS_MODE`.
- Event decoders include `hid_go_version_event()`, `hid_go_feature_status_event()`, `hid_go_motor_event()`, `hid_go_fps_dpi_event()`, `hid_go_light_event()`, `hid_go_device_status_event()`, and `hid_go_os_mode_cfg_event()`.
- `hid_go_raw_event()` consumes configuration replies or forwards non-configuration input reports through `hid_input_report()`.
- `mcu_property_out()` sends synchronous 64-byte output reports and waits on `send_cmd_complete`.
- `LEGO_DEVICE_ATTR_*`, `LEGO_CAL_DEVICE_ATTR()`, and `LEGO_DEVICE_STATUS_ATTR()` generate the sysfs ABI for MCU, dongle, left/right handles, touchpad, and calibration status.
- `go_cdev_rgb` and `go_rgb_subled_info[]` expose joystick-ring RGB LEDs through the multicolor LED class.

## Control Flow
`hid_go_probe()` marks the device with `HID_QUIRK_INPUT_PER_APP` and `HID_QUIRK_MULTI_INPUT`, parses the descriptor, starts HID with `HID_CONNECT_DEFAULT`, opens the device, and checks the USB endpoint. Non-`0x83` endpoints remain generic HID devices. The configuration endpoint calls `hid_go_cfg_probe()`, which creates sysfs groups, registers the RGB LED class device, adds RGB attributes to that LED device, initializes completion state, and schedules `cfg_setup()`.

`cfg_setup()` queries version information for the USB MCU, TX dongle, left controller, and right controller. Sysfs show/store methods issue synchronous GET/SET packets via `mcu_property_out()`. Responses enter `hid_go_raw_event()`, which filters for 64-byte packets on endpoint `0x83`, dispatches by command ID and command, updates cached fields, completes the wait, and returns the decoder result. Packets that are not configuration replies are forwarded back into HID input handling so gameplay reports still generate events.

RGB sysfs and LED brightness updates build six-byte profile payloads from cached effect, RGB intensities, brightness, and speed. FPS DPI store validates one of `500`, `800`, `1200`, or `1800`. Calibration stores accept `start`/`stop` strings and status attributes return cached calibration result text.

## Dependencies
- HID core parse/start/open/raw-event/output-report/input-report APIs from `<linux/hid.h>`.
- USB endpoint inspection from `<linux/usb.h>`.
- Kernel completion, mutex guard, delayed work, sysfs, kstrto*, devres, unaligned big/little-endian helpers, and LED multicolor APIs.
- Device IDs from `hid-ids.h` for Lenovo Legion Go 2 modes.
- Generic HID input mapping in `hid-input.c` for forwarded gameplay reports and multi-input behavior.

## Integration Points
- Endpoint `0x83` is the configuration interface; other interfaces bind through the same driver but behave as generic HID input/hidraw devices.
- Sysfs top-level groups expose MCU controls, TX dongle details, left and right handle configuration/calibration, and touchpad vibration/enabled state.
- The LED class exposes `go:rgb:joystick_rings` plus RGB mode/effect/profile/speed/enabled attributes.
- `hid_input_report()` in the passthrough path is critical for preserving input events when `.raw_event` receives ordinary HID packets.

## Risks
- `drvdata` is a single global instance, so multiple Go devices would collide on state, completion, mutex, delayed work, and LED pointers.
- `mcu_property_out()` converts timeout to `-EBUSY` internally but returns `0` at the end, hiding failed waits from callers.
- Some attribute definitions look suspicious: right-controller `imu_enabled_right` uses `FEATURE_IMU_BYPASS`, and `reset_right` is generated with `LEFT_CONTROLLER`, so sysfs actions may target the wrong command/device.
- `hid_go_cfg_remove()` does not cancel `go_cfg_setup` before removing groups and stopping hardware, so delayed setup work may race with removal.
- RGB speed is described as inverted for device delay semantics; cached value and displayed value must be checked carefully for user-facing consistency.
- Hard-coded endpoint and packet sizes mean firmware/interface changes can bypass configuration handling or misroute reports.

## Test/Build Signals
- Build success requires the Lenovo Go 2 IDs, multicolor LED support, and the referenced HID/input APIs.
- Probe should show generic startup for non-configuration interfaces and configuration startup for endpoint `0x83`.
- Input tests should verify gameplay reports still reach evdev through raw-event passthrough.
- Sysfs tests should cover version reads for MCU/dongle/left/right, OS mode, gamepad mode, FPS DPI, rumble intensity/mode, IMU toggles, touchpad vibration, reset, and calibration controls/status.
- LED tests should verify brightness, RGB profile, mode, speed, effect, and enable controls produce device-visible changes.
