# Research: sources/linux/drivers/hid/hid-playstation.c

## Purpose

This driver supports Sony PlayStation controllers, including DualShock 4, the DualShock 4 USB dongle, DualSense, and DualSense Edge variants over USB and Bluetooth. It replaces generic HID input with controller-specific input devices, sensor calibration, touchpad handling, battery reporting, LEDs/lightbar control, force feedback, audio jack and microphone handling for DualSense USB, and sysfs hardware/firmware metadata.

## Important APIs and Data Structures

`struct ps_device` is the common base for all supported controllers. It stores list membership for duplicate detection, `hid_device`, spinlock, player id, battery power-supply state, input device name, MAC address, hardware/firmware versions, and per-model `parse_report`/`remove` callbacks.

`struct dualsense` extends the base with gamepad, sensors, touchpad, optional headset jack, calibration arrays, sensor timestamp state, rumble state, multicolor lightbar, microphone and audio-routing state, player LEDs, output work, DMA buffer, and Bluetooth sequence number. Packed DualSense report structs describe USB/BT input reports and USB/BT output reports with common payload sections and CRC support.

`struct dualshock4` extends the base with gamepad, sensors, touchpad, dongle hotplug state/work, calibration arrays, Bluetooth poll interval, rumble, RGB lightbar and blink state, output work, and output buffer. Packed DS4 report structs model USB/BT input, touch reports, and output reports.

Shared helpers include `ps_gamepad_create()`, `ps_sensors_create()`, `ps_touchpad_create()`, `ps_device_register_battery()`, `ps_get_report()`, `ps_check_crc32()`, `ps_led_register()`, and `ps_lightbar_register()`.

## Control Flow

Module init registers `ps_driver`. `ps_probe()` parses HID, starts with `HID_CONNECT_HIDRAW`, opens hardware, and dispatches by `id->driver_data` to either `dualshock4_create()` or `dualsense_create()`.

Both create paths allocate model state with devm, patch `hdev->version` with `HID_PLAYSTATION_VERSION_PATCH`, initialize the base lock and callbacks, allocate the largest output-report buffer, retrieve a MAC address, set `hdev->uniq`, retrieve firmware metadata, add the device to the global list to reject duplicate USB/Bluetooth connections, fetch calibration data, create input devices, register battery, register LEDs, assign a player id, and schedule default LED state.

Raw input enters `ps_raw_event()` and is delegated through the base `parse_report`. DualSense parsing accepts USB report 1 or Bluetooth report 0x31 with CRC verification, reports gamepad axes/buttons, toggles microphone mute on button edge, updates USB audio jack routing state, calibrates gyro/accelerometer samples, accumulates sensor timestamps, reports two touch contacts, and updates battery capacity/status. DualShock4 parsing accepts full USB/BT reports, validates BT CRC, supports a minimal BT report for third-party pads, reports gamepad/sensors/touchpad, and interprets battery/cable state. The DS4 dongle wrapper watches connection state, schedules calibration on hotplug, and forwards reports only once connected and calibrated.

Output changes are asynchronous. Rumble, LEDs, microphone mute, audio routing, player LED state, and DS4 Bluetooth poll interval set flags under the base spinlock and schedule model-specific work. The output workers build USB or BT reports, set valid flags, copy cached state, apply Bluetooth CRCs and required control flags, then send with `hid_hw_output_report()`.

Removal removes the device from the duplicate list, releases the player id, cancels model work, closes HID, and stops hardware.

## Dependencies

The driver depends on HID core, hidraw connection, input and multitouch, input force feedback when `CONFIG_PLAYSTATION_FF` is enabled, LED and multicolor LED subsystems, power supply, IDA allocation, global mutex/list handling, workqueues, CRC32, unaligned access helpers, bitfield helpers, and PlayStation ids from `hid-ids.h`.

## Integration Points

The HID id table binds Sony PS4 controller revisions, the PS4 USB dongle, PS5 DualSense, and DualSense Edge over USB and Bluetooth. User-visible integration includes separate evdev devices for gamepad, motion sensors, touchpad, and DualSense USB headset jack; LED class devices for lightbar/player LEDs; power-supply devices named by MAC address; and sysfs `firmware_version` and `hardware_version` attributes. Duplicate detection integrates USB/Bluetooth instances by MAC address.

## Risks

Report layouts, sizes, and CRC seeds are protocol-critical. Any struct packing or offset change can break parsing or hardware output. Calibration denominators can be zero on clones or broken devices; the driver has fallbacks that must be preserved. Workqueue scheduling shares state with raw-event and LED/FF callbacks, so spinlock coverage is central. Duplicate detection depends on reliable MAC retrieval. DS4 dongle support has a calibration state machine that must avoid processing uncalibrated sensor data. Output workers for Bluetooth must maintain sequence/control flags and CRCs or controllers may ignore reports.

## Test and Build Signals

Build signals include HID, input, LED, power-supply, CRC, and optional force-feedback configurations. Runtime validation includes successful registration logs with hardware/firmware versions, distinct evdev devices, correct axes/buttons/hats, calibrated motion sensor values and timestamps, multitouch reporting, battery status updates, FF rumble output, LED/lightbar changes, DualSense microphone mute LED/audio routing on USB, DS4 Bluetooth polling, dongle hotplug calibration, and rejection of duplicate USB/Bluetooth connections for the same MAC.
