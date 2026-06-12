# Research: sources/linux/tools/testing/selftests/hid/tests/base_gamepad.py

## Purpose

`tests/base_gamepad.py` provides reusable gamepad and joystick device models for hid-tools tests. It maps HID fields to Linux evdev buttons and axes, maintains synthetic controller state, and generates input reports for button, stick, and hat-switch scenarios.

## Important APIs/Data Structures

- `InvalidHIDCommunication` signals attempts to set buttons that the modeled device does not expose.
- `GamepadData` is an empty attribute container passed into report generation.
- `AxisMapping` maps a HID usage name to a libevdev `EV_ABS` code, defaulting to `ABS_<usage>`.
- `BaseGamepad` defines standard gamepad `buttons_map`, `axes_map`, persistent button/stick/hat state, `store_axes()`, `create_report()`, and `event()`.
- `JoystickGamepad` specializes button names and axis mappings for joystick devices, using rudder and throttle for the right stick.

## Control Flow

Constructors pass the descriptor and application type to `BaseDevice`, initialize neutral axes at `(127, 127)`, default the hat switch to 15, and collect usage names from parsed input reports matching the application. `create_report()` merges requested button and axis updates with stored state, validates button ids, fills a `GamepadData` object with `bN`, axis, and `hatswitch` attributes, then delegates to `BaseDevice.create_report()`. `event()` sends the resulting report through `call_input_event()` and returns the raw report for debug logging.

## Dependencies

The module depends on libevdev, `BaseDevice`, hid-tools report generation, and `BusType`. It assumes report descriptors contain compatible usage names for the attributes set on `GamepadData`.

## Integration Points

`test_gamepad.py` imports `BaseGamepad`, `JoystickGamepad`, and `AxisMapping` to define Saitek, Asus, and Raptor devices. The common test class in `test_gamepad.py` uses the maps and `event()` method to validate kernel evdev output for buttons, sticks, and hat switches.

## Risks

The code is descriptor-sensitive: field names in parsed descriptors must match attribute names such as `x`, `y`, `z`, `rz`, `rudder`, `throttle`, and `hatswitch`. State is persistent across reports by design, so tests must explicitly release buttons or reset axes when needed. `JoystickGamepad` defines `store_right_joystick()` but `BaseGamepad.create_report()` calls `store_axes()`, so axis behavior depends on the `axes_map` override rather than that method.

## Test/Build Signals

Runtime signals are generated reports that the kernel maps to expected libevdev events in `test_gamepad.py`. Button press/release events, absence of unchanged-axis events, and correct hat-switch ABS events confirm that this helper produces descriptor-compatible reports.
