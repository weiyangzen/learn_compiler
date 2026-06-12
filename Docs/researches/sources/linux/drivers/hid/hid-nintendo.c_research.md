# Research: sources/linux/drivers/hid/hid-nintendo.c

## Purpose

This file implements the HID driver for Nintendo Switch controllers, including Joy-Con, Pro Controller, Charging Grip, and several Nintendo Switch Online classic controllers over USB and Bluetooth. It handles controller initialization, subcommands, input parsing, calibration, rumble, IMU reporting, LEDs, battery reporting, suspend/resume, and HID device registration.

## Important APIs and data structures

- `struct joycon_ctlr` is the central per-controller state: HID/input devices, player LED IDs, controller type/state, locks, MAC address, synchronous command wait state, calibration records, battery state, rumble queue/workqueue, and IMU timing state.
- Protocol structures include `joycon_subcmd_request`, `joycon_subcmd_reply`, `joycon_rumble_output`, `joycon_imu_data`, and `joycon_input_report`.
- Calibration structures `joycon_stick_cal` and `joycon_imu_cal` store parsed stick and accelerometer/gyro calibration.
- Static button-mapping tables map controller-specific button bits to Linux input codes.
- LED, power-supply, input, force-feedback, and HID callbacks integrate the controller with multiple kernel subsystems.

## Control flow

Probe allocates `joycon_ctlr`, initializes locks/wait queues/workqueue, parses HID, modifies the HID version for userspace controller mapping, starts HIDRAW-only hardware, opens HID IO, and calls `joycon_init`. Initialization performs USB handshakes and baud-rate setup when applicable, reads controller info and MAC/type, reads stick and IMU calibration with fallbacks, enables the IMU, sets full report mode, and enables rumble. Probe then registers player/home LEDs, a battery power supply, the main input device, optional IMU input device, and optional rumble support before entering read state. Raw HID events are routed through `nintendo_hid_event`; matching replies wake synchronous senders, while normal input reports are parsed for battery, sticks, D-pad, buttons, rumble acknowledgements, and IMU samples. Rumble requests are encoded into controller-specific frequency/amplitude packets and processed on a workqueue. Suspend changes state to prevent blocking subcommand loops; USB resume reruns initialization.

## Dependencies

The driver depends on HID core raw events and HIDRAW connection, Linux input and force-feedback APIs, workqueues, wait queues, spinlocks and mutexes, LED class devices, power supply registration, IDA player ID allocation, unaligned little-endian helpers, and Nintendo IDs from `hid-ids.h`.

## Integration points

Userspace sees standard evdev gamepad controls, optional accelerometer/gyro input, force-feedback rumble, LED class devices for player and home LEDs, a power-supply battery device, and HIDRAW access. Device matching covers Nintendo USB and Bluetooth IDs for Pro Controller, Joy-Con left/right, Charging Grip, SNES, Genesis, and N64 controllers. The driver also preserves enough identity information, including MAC and adjusted version, for userspace libraries that distinguish controller mappings.

## Risks

The synchronous command path depends on matching reply IDs while input reports continue to arrive asynchronously; state-machine mistakes can deadlock waits or consume normal reports. Bluetooth rate limiting is critical because sending subcommands or rumble too quickly can disconnect controllers. Calibration reads can fail and fall back to defaults, reducing accuracy. Controller type detection is more reliable than PID for some classic controllers, so using product IDs after initialization would be risky. Removal must stop subcommand attempts, destroy rumble workqueues, free player IDs, and close HID in the right order. Suspend avoids blocking loops by changing state, but USB resume must restore report mode, IMU, and rumble.

## Test and build signals

Build signals include explicit `module_init`/`module_exit`, `hid_register_driver`, `MODULE_DEVICE_TABLE`, and GPL/module author metadata. Runtime signals include successful HID parse/start/open, controller info and MAC logs, successful report-mode and rumble/IMU enable commands, registered input/IMU/LED/power-supply devices, correct button/stick/D-pad and MSC timestamp events, working FF rumble, battery updates from reports, and successful USB resume reinitialization.
