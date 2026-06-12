# Research: sources/linux/drivers/hid/hid-lenovo-go-s.c

## Purpose
This driver supports Lenovo Legion Go S series gamepad devices. It lets the normal HID stack handle gameplay interfaces while treating endpoint `0x84` as a configuration interface for MCU commands, sysfs controls, RGB LED settings, touchpad options, IMU/gamepad settings, mouse wheel step, OS mode, and manufacturing/version data.

## Important APIs/Data Structures
- Global `struct hid_gos_cfg drvdata` caches the active configuration HID device, command completion, mutex, delayed setup work, LED device pointer, and all MCU-backed state values.
- `struct command_report` is the 64-byte command format with `cmd`, `sub_cmd`, and payload data; `struct version_report` is used for firmware version decoding.
- `enum mcu_command_index`, `enum feature_status_index`, `enum touchpad_config_index`, `enum rgb_config_index`, and `enum test_command_index` define the command protocol.
- Text tables such as `feature_enabled_text[]`, `gamepad_mode_text[]`, `os_type_text[]`, `poll_rate_text[]`, `dpad_mode_text[]`, `touchpad_mode_text[]`, `rgb_mode_text[]`, and `rgb_effect_text[]` define sysfs string ABI values.
- `hid_gos_raw_event()` decodes endpoint-specific responses and completes synchronous waits.
- `mcu_property_out()` serializes 64-byte output reports and waits for `send_cmd_complete`.
- `LEGOS_DEVICE_ATTR_RW()` and `LEGOS_DEVICE_ATTR_RO()` generate many sysfs attribute handlers.
- `gos_cdev_rgb` and `gos_rgb_subled_info[]` expose the joystick-ring RGB LED through the multicolor LED class.

## Control Flow
`hid_gos_probe()` parses and starts each matched HID interface with `HID_CONNECT_HIDRAW`, opens it, and checks the USB endpoint address. Non-configuration endpoints remain generic HID devices. Endpoint `GO_S_CFG_INTF_IN` calls `hid_gos_cfg_probe()`, which stores global driver data, creates grouped sysfs attributes, registers the multicolor LED, attaches RGB attribute groups to the LED device, initializes the completion, and schedules delayed startup work.

`cfg_setup()` runs after probe to query MCU ID, firmware version, touchpad manufacturer/version, IMU manufacturer, and OS mode. Sysfs show/store methods call `mcu_property_out()` to issue GET or SET commands. Responses arrive through `hid_gos_raw_event()`, which validates endpoint and packet size, dispatches by command, updates cached state, logs the packet, and completes the waiter.

RGB writes combine cached effect, per-channel intensities, brightness, and speed into profile payloads sent through `SET_RGB_CFG`. LED brightness updates use `hid_gos_brightness_set()`. Reset-resume re-sends cached OS mode, reads it back, and verifies the device kept the requested state. Remove cancels setup work, removes sysfs groups, closes and stops the HID device.

## Dependencies
- HID, USB endpoint inspection, completions, mutex guards, delayed work, jiffies timeouts, sysfs, kstrto* parsers, unaligned helpers, and devres APIs from kernel headers.
- Multicolor LED subsystem through `<linux/led-class-multicolor.h>`.
- Device IDs from `hid-ids.h` for QHE Lenovo Legion Go S XInput/DInput IDs.
- Generic HID input/hidraw handling for non-configuration interfaces.

## Integration Points
- HID raw events on endpoint `0x84` are consumed as configuration replies; other endpoints are left to standard HID input.
- Sysfs groups expose `gamepad`, `imu`, top-level MCU OS mode/ID, `mouse`, and `touchpad` configuration.
- The LED class exposes `go_s:rgb:joystick_rings` plus RGB configuration attributes on the LED device.
- Resume integration is through the driver's `.reset_resume` callback for the configuration endpoint.

## Risks
- `drvdata` is a single global instance, so multiple attached Go S devices would share cached state, completion, mutex, and LED pointers.
- `mcu_property_out()` sets `ret` to `-EBUSY` on timeout but returns `0` unconditionally at the end, which can hide timeout/interruption failures from sysfs callers.
- The raw-event path returns `-EINVAL` on malformed endpoint packets; callers must tolerate that from a HID raw-event callback.
- Sysfs store methods use `size = 0` for value zero in several commands, assuming zero is represented by omitting payload data.
- Remove holds `cfg_mutex` while canceling delayed work; work or sysfs paths that also need the mutex must avoid deadlock.
- Many sysfs values are backed by cached state updated asynchronously by raw events, so failed or late responses can expose stale values.

## Test/Build Signals
- Build success requires the 2026 Lenovo Go S IDs and multicolor LED support.
- Probe logs/debug output should show non-configuration endpoints started generically and endpoint `0x84` started as the configuration interface.
- Sysfs tests should read/write gamepad mode, poll rate, D-pad mode, OS mode, touchpad modes, IMU flags, mouse step, and RGB settings.
- LED tests should change brightness and per-profile RGB attributes and verify the device responds.
- Reset-resume tests should verify OS mode is restored and read back successfully.
