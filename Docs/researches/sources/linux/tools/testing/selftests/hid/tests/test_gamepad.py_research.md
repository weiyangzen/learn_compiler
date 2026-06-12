# Research: sources/linux/tools/testing/selftests/hid/tests/test_gamepad.py

## Purpose

`tests/test_gamepad.py` validates kernel HID input mapping for several gamepad and joystick descriptors. It exercises common button, dual-button, analog stick, and hat-switch behavior, plus a HID-BPF descriptor fixup path for a Raptor Mach 2 joystick.

## Important APIs/Data Structures

- `BaseTest.TestGamepad` is a reusable test class layered on `base.BaseTestCase.TestUhid`.
- `send_initial_state()` sends an empty report before each test so axes start from a known state.
- `assert_button()`, `_get_libevdev_abs_events()`, and `_test_joystick_press()` implement common button and axis assertions.
- `SaitekGamepad`, `AsusGamepad`, and `RaptorMach2Joystick` model concrete devices with embedded descriptors, VID/PID tuples, button sets, axis maps, and hat-switch defaults.
- `TestRaptorMach2Joystick.hid_bpfs` requests `FR-TEC__Raptor-Mach-2.bpf.o` with report descriptor fixup waiting.

## Control Flow

The shared fixture creates the requested device class and waits for its evdev node. Each test sends reports with the device's `event()` method, drains events with `next_sync_events()`, logs reports, and verifies libevdev input events or current values. Button tests press and release each exposed button and test two-button state retention. Stick tests move left and right axes to intermediate and edge positions and verify only changed, non-neutral axes emit events. Hat-switch tests are parametrized for north/east/south/west and skip devices whose parsed descriptor lacks the usage.

For the Raptor device, the base fixture loads a HID-BPF object from the kernel tree and waits for a rebind because the BPF object has a report descriptor fixup. Its `event()` converts hat values to degrees in 30-degree increments to match the fixed descriptor semantics.

## Dependencies

The file depends on `base.py`, `base_gamepad.py`, libevdev, pytest, hid-tools, UHID, evdev, and optional `udev-hid-bpf` plus an in-tree BPF object for the Raptor case. It also uses `BusType` to assign USB identity data.

## Integration Points

The modeled descriptors feed the shared hid-tools UHID harness and the kernel HID parser. The assertions check Linux evdev mappings such as `BTN_*`, `ABS_X`, `ABS_Y`, `ABS_Z`, `ABS_RZ`, `ABS_RUDDER`, `ABS_THROTTLE`, `ABS_HAT0X`, and `ABS_HAT0Y`. The Raptor class integrates the Python tests with the kernel HID-BPF descriptor-fixup mechanism.

## Risks

Descriptor accuracy is critical: a byte-level descriptor change can alter parsed fields, evdev node classification, or axis scaling. Axis tests assume neutral value 127 for most devices, while Raptor has a special hat null value. The HID-BPF-dependent test can skip or fail outside a kernel-tree environment or without `udev-hid-bpf`. Event comparisons are sensitive to prior state, which is why the initial-state fixture is important.

## Test/Build Signals

Signals include pytest collection of the three concrete test classes, successful UHID device creation, expected evdev node matching for gamepad/joystick applications, correct button and ABS events, hat-switch parameter cases passing or explicitly skipping for incompatible descriptors, successful BPF load/unload for Raptor, and unchanged kernel taint.
