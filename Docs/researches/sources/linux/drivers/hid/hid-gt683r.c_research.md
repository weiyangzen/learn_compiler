# Research: sources/linux/drivers/hid/hid-gt683r.c

## Purpose
`hid-gt683r.c` provides LED control for the MSI GT683R laptop LED panel. It registers three LED class devices for back, side, and front panels and a sysfs mode attribute that switches between normal, audio-reactive, and breathing modes.

## Important APIs/data structures
`enum gt683r_led_mode` defines device protocol modes, and `enum gt683r_panels` indexes the three panel LEDs. `struct gt683r_led` stores the HID device, LED class devices, mutex, work item, per-panel brightness state, and selected mode. `gt683r_led_snd_msg()` sends 8-byte HID feature reports through `hid_hw_raw_request()`.

## Control flow
Probe allocates state, initializes mutex/work, parses HID, starts hardware with `HID_CONNECT_HIDRAW`, creates named LED class devices, and attaches the `gt683r` sysfs attribute group to each LED. Brightness changes update per-panel state and schedule work. `gt683r_led_work()` builds a bitmask of enabled panels, sends the LED mask report, then sends either the configured mode or off mode. Remove unregisters LEDs, flushes work, and stops HID.

## Dependencies
The driver depends on HID raw feature reports, LED class registration, workqueues, mutexes, managed allocation, and `hid-ids.h` for MSI vendor/product IDs.

## Integration points
It registers as `gt683r_led` for `USB_VENDOR_ID_MSI` and `USB_DEVICE_ID_MSI_GT683R_LED_PANEL`. Userspace sees three LED devices named from the HID device plus `back`, `side`, and `front`, each with a `gt683r/mode` attribute.

## Risks
The protocol is hard-coded to 8-byte feature reports with report ID `0x01`; any firmware variation can fail. The mode attribute is exposed per LED but controls shared device state. Brightness is binary despite LED class brightness type. Work errors are logged only by lower send helpers and do not propagate to the original sysfs write or brightness callback.

## Test/build signals
Build requires HID and LED class support. Runtime validation includes LED class registration, successful feature-report writes for panel masks and modes, correct off behavior when no panels are bright, and cleanup after removal. Failure tests should cover report-send short writes, allocation failures during probe, and mode values outside 0..2.
