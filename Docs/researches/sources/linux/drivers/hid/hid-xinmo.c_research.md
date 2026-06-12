# Research: sources/linux/drivers/hid/hid-xinmo.c

## Purpose
This file implements a narrow HID event quirk for Xin-Mo arcade controllers. It clamps negative axis events from `-2` to `-1` so they match the logical minimum declared by the device descriptor and are not discarded by HID input bounds checking.

## Important APIs/Data Structures
- `xinmo_event()` is the HID `.event` callback and handles ABS_X, ABS_Y, ABS_Z, and ABS_RX.
- `xinmo_devices[]` binds the callback to the Xin-Mo Dual Arcade and THT 2P Arcade USB IDs.
- `xinmo_driver` registers the device table and event callback with the HID core.

## Control Flow
The generic HID path parses and starts the device. For mapped input events, the HID core calls `xinmo_event()`. If the usage is one of the affected absolute axes and the value is less than `-1`, the driver emits a replacement input event with value `-1` and returns `1` to consume the original out-of-bounds event. Other usages and in-range values pass through unchanged.

## Dependencies
- Includes HID, device, kernel, module headers, and `hid-ids.h`.
- Relies on the generic HID input layer already having created `field->hidinput->input`.

## Integration Points
- Integrates at the HID event-filter layer rather than descriptor fixup, leaving parsing and input-device registration to the HID core.
- Makes affected joystick axes usable by Linux input consumers that expect values within the declared logical range.

## Risks
- Only four axes are clamped; if related devices report `-2` on other axes, those events remain filtered by generic HID input handling.
- The callback assumes `field->hidinput` is valid for the affected usages, as expected in normal HID input delivery.

## Test/Build Signals
- Build signal: the driver should compile as a small HID quirk module with the listed USB IDs.
- Runtime signal: moving arcade controls to negative extremes should produce `-1` ABS events instead of dropped events.
