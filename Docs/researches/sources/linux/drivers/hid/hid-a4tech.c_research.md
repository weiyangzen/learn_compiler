# Research: sources/linux/drivers/hid/hid-a4tech.c

## Purpose
This driver handles A4Tech HID mouse devices with nonstandard two-wheel reporting. It fixes devices that either use a button usage to indicate horizontal-wheel mode or emit a vendor-specific wheel-orientation usage after a delayed wheel value. The goal is to expose correct vertical and horizontal wheel events, including high-resolution wheel events, through the Linux input layer.

## Important APIs/Data Structures
- Quirk bits `A4_2WHEEL_MOUSE_HACK_7` and `A4_2WHEEL_MOUSE_HACK_B8` select the two supported workarounds from `id->driver_data`.
- `A4_WHEEL_ORIENTATION` is the nonstandard Generic Desktop usage `0xb8` used by some devices to choose vertical versus horizontal interpretation of the previous wheel report.
- `struct a4tech_sc` stores per-device quirk flags, a `hw_wheel` boolean state for the usage-7 hack, and `delayed_value` for the orientation-after-wheel hack.
- Driver callbacks are `a4_input_mapping()`, `a4_input_mapped()`, `a4_event()`, and `a4_probe()`.
- `a4_devices[]` binds the driver to selected A4Tech USB IDs from `hid-ids.h`.

## Control Flow
`a4_probe()` allocates `struct a4tech_sc`, copies quirk data from the matched device ID, attaches it with `hid_set_drvdata()`, parses the descriptor, and starts HID hardware with normal connections. During input mapping, the B8 orientation usage is suppressed so it does not become an independent input control, while mapped high-resolution wheel usages cause horizontal wheel capabilities to be advertised. At event time, the B8 path first stores `REL_WHEEL_HI_RES` in `delayed_value`, then consumes the following orientation usage and emits either vertical wheel or horizontal wheel events. The usage-7 path consumes usage `0x00090007` as a mode switch and converts later wheel events into horizontal-wheel reports while `hw_wheel` is set.

## Dependencies
- Uses the Linux HID core for parsing, matching, per-device data, and event callbacks.
- Uses the input subsystem for `EV_REL`, `REL_WHEEL`, `REL_HWHEEL`, and high-resolution wheel reporting.
- Uses device-managed allocation through `devm_kzalloc()`.
- Depends on A4Tech USB vendor/product IDs from `hid-ids.h`.

## Integration Points
- Registered as a HID driver through `module_hid_driver(a4_driver)`.
- Hooks into HID input mapping before and after default mapping to suppress nonstandard usages and advertise extra relative axes.
- Hooks into HID event delivery to consume raw HID usages and synthesize input events with `input_event()`.
- Leaves normal HID parsing and most input mapping to the HID core, limiting its behavior to known device IDs and quirk bits.

## Risks
- The B8 workaround assumes report ordering: the wheel value must arrive before the orientation usage. Reordered or missing reports could reuse stale `delayed_value`.
- `value * 120` for high-resolution wheel conversion assumes the delayed value is a low-resolution wheel detent count.
- The usage-7 workaround tracks mode as a persistent boolean; missing release or malformed reports could leave horizontal-wheel mode active longer than intended.
- Suppressing usages with `return -1` is necessary for these quirks but could hide useful controls if applied to an incorrectly matched device.
- There is no explicit remove callback; teardown relies on HID core and device-managed allocation.

## Test/Build Signals
- Build signal: the file should compile as a HID module with `CONFIG_HID_A4TECH` and the referenced A4Tech IDs available in `hid-ids.h`.
- Runtime signal: affected mice should expose both `REL_HWHEEL` and `REL_HWHEEL_HI_RES` capabilities.
- Runtime signal: vertical wheel movement should remain vertical, while device-specific horizontal-wheel gestures should produce `REL_HWHEEL` and high-resolution horizontal events.
- Regression signal: ordinary buttons and non-wheel relative axes on matched devices should still follow the default HID input path.
