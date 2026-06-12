# Research: sources/linux/drivers/hid/hid-elan.c

## Purpose
This driver supports selected ELAN HID touchpads, including HP Pavilion X2 USB touchpad covers and I2C ELAN touchpads. It suppresses broken native HID mappings, creates a proper multitouch input device, decodes vendor report formats, enables multitouch mode, and optionally registers a mute LED.

## Important APIs/Data Structures
- `struct elan_drvdata` stores the custom input device, previous USB multitouch report, mute LED class device and state, maximum X/Y coordinates, and X/Y resolution.
- Report IDs include `ELAN_SINGLE_FINGER`, `ELAN_MT_FIRST_FINGER`, `ELAN_MT_SECOND_FINGER`, and `ELAN_MT_I2C`.
- Feature-report constants `ELAN_FEATURE_REPORT`, `ELAN_PARAM_MAX_X`, `ELAN_PARAM_MAX_Y`, and `ELAN_PARAM_RES` are used to query dimensions and resolution.
- `elan_get_device_param()` performs the set-report/get-report command pair for one parameter.
- `elan_report_mt_slot()` converts a five-byte finger record into multitouch slot state, X/Y position, and pressure.
- `elan_usb_report_input()` and `elan_i2c_report_input()` decode the two supported packet formats.
- `elan_mute_led_set_brigtness()` and `elan_init_mute_led()` integrate an optional audio mute LED with the LED subsystem.

## Control Flow
`elan_probe()` allocates driver data, parses HID, starts hardware, ignores non-touchpad USB interfaces, verifies the custom input device was registered, sends the feature report that enables multitouch and disables mouse emulation, and registers the mute LED for devices marked with `ELAN_HAS_LED`.

`elan_input_mapping()` returns `-1` for ELAN touch reports so the generic HID input layer does not map them. `elan_input_configured()` queries maximum X/Y and resolution, allocates a separate `input_dev`, sets multitouch ABS parameters and buttonpad properties, initializes five multitouch slots, sets resolution, registers the input device, and stores it in driver data.

`elan_raw_event()` accepts only known ELAN report IDs and expected sizes. USB single-finger packets update all five slots from one packet. USB two-finger reporting saves `ELAN_MT_FIRST_FINGER` in `prev_report` and waits for `ELAN_MT_SECOND_FINGER` before reporting both fingers and syncing. I2C packets contain all active fingers in one 32-byte packet and are decoded in a single pass.

## Dependencies
- Linux HID core for parse/start, raw requests, raw-event callbacks, input mapping, and driver data.
- Linux input multitouch core for slot management, ABS axes, buttonpad property, and input device registration.
- Linux LED subsystem for the optional `elan:red:mute` LED and audio-mute trigger.
- Linux USB helpers for filtering the correct USB interface number.
- `hid-ids.h` for ELAN HP and Toshiba/SB device IDs.

## Integration Points
- Registers HID driver `elan` for two USB ELAN HP X2 IDs and two HID-I2C ELAN IDs.
- Creates a custom input device named `Elan Touchpad` instead of relying on generic HID input mappings.
- Uses HID feature reports to query geometry, start multitouch mode, and drive the mute LED.
- USB devices expose only interface `ELAN_TP_USB_INTF` as the touchpad; other interfaces on the same physical device are ignored by this driver's custom behavior.

## Risks
- USB two-report multitouch handling depends on receiving first and second reports in order; missing second reports leave `prev_report` stale until replaced.
- Dimension and resolution queries are mandatory for input registration; devices that reject the feature command fail probe.
- The report parser assumes fixed packet sizes and bit layouts; firmware changes can silently drop reports by returning zero from `raw_event()`.
- The mute LED brightness function name contains a typo but is functionally referenced correctly; renaming it would need callback updates.
- `input_abs_set_res()` is applied to `ABS_X` and `ABS_Y` while the device primarily sets `ABS_MT_POSITION_X/Y`; this should be reviewed if resolution reporting changes.

## Test/Build Signals
- Build requires HID, HID-I2C/USB matching support, input multitouch, and LED class APIs.
- Probe validation should confirm parameter feature reports succeed, custom input registration occurs, and multitouch mode is enabled.
- Runtime validation should cover one-finger USB reports, paired two-finger USB reports, I2C multi-finger packets, buttonpad clicks, coordinate inversion on Y, pressure reporting, and five-slot liftoff behavior.
- LED-equipped devices should validate that the `audio-mute` trigger changes the HID feature report and that unplug returns `-ENODEV` without noisy errors.
