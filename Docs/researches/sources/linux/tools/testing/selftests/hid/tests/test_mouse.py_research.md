# Research: sources/linux/tools/testing/selftests/hid/tests/test_mouse.py

## Purpose

This file defines reusable UHID mouse device models and pytest cases for Linux HID mouse input handling. It covers basic buttons and relative motion, wheel and horizontal-wheel reporting, high-resolution wheel resolution multipliers, a Xiaomi/Mi multi-report mouse layout, and a syzbot-derived malformed descriptor edge case.

The tests verify descriptor-driven report serialization, libevdev event output, button state persistence, relative axis events, wheel high-resolution compatibility, feature-report negotiation, and resilience to a bad report descriptor with zero-sized features.

## Important APIs/Data Structures

- A compatibility block aliases `REL_WHEEL_HI_RES` and `REL_HWHEEL_HI_RES` to raw relative codes when older python-libevdev lacks named constants.
- `InvalidHIDCommunication` is raised by device stubs when the kernel sends an unexpected feature report request.
- `MouseData` is an empty dynamic report-data container consumed by `UHIDTestDevice.create_report()`.
- `BaseMouse(base.UHIDTestDevice)` tracks `left`, `right`, and `middle` button state and provides:
  - `create_report(x, y, buttons=None, wheels=None, reportID=None)` to populate button, X/Y, vertical wheel, and AC Pan fields.
  - `event(x, y, buttons=None, wheels=None)` to send one encoded report.
- `ButtonMouse` defines a three-button relative mouse descriptor and `fake_report()` for direct byte-level validation of report serialization.
- `WheelMouse` adds vertical wheel support and `wheel_multiplier`.
- `TwoWheelMouse` adds 16 buttons, 16-bit X/Y, vertical wheel, horizontal AC Pan, and `hwheel_multiplier`.
- `MIDongleMIWirelessMouse` models a USB device `(0x2717, 0x003B)` whose buttons/wheels and X/Y movement are split across report IDs 1 and 2, with extra consumer controls on report ID 3.
- `ResolutionMultiplierMouse` implements a feature-report callback for report ID `0x12`; successful SET_REPORT changes `wheel_multiplier` to 4.
- `BadResolutionMultiplierMouse` simulates SET_REPORT failure by returning `32` and preserving multipliers at 1.
- `BadReportDescriptorMouse` overrides evdev readiness/event methods to handle a malformed descriptor with no real input nodes and waits for a zero-sized feature SET_REPORT path.
- `ResolutionMultiplierHWheelMouse` models both vertical and horizontal high-resolution wheel multipliers, setting each to 12 after feature negotiation.

## Control Flow

Concrete pytest classes create a specific mouse model through `create_device()`. Common tests in `BaseTest.TestMouse` send button and movement reports, collect `next_sync_events()`, and assert expected libevdev `EV_KEY` and `EV_REL` events plus `syn_event`.

`TestSimpleMouse.test_rdesc()` does not depend on kernel input output; it compares `ButtonMouse.fake_report()` with descriptor-driven `create_report()` for several button and axis combinations, then expects `hidtools.hid.RangeError` for an out-of-range Y value.

Wheel tests first inspect evdev capabilities to determine whether the running kernel exposes high-resolution wheel events. Basic wheel tests expect coarse `REL_WHEEL`/`REL_HWHEEL` events and, when supported, matching high-resolution events scaled by 120 units per detent. Resolution-multiplier tests skip multiplier-specific checks when the kernel lacks high-resolution support, otherwise they validate fractional high-resolution accumulation until a full detent produces a coarse wheel event.

Feature-report device classes receive kernel SET_REPORT calls through `set_report()`. The callbacks validate report type, report number, and payload before updating multipliers or simulating errors. The malformed descriptor class uses `is_ready()` to wait until its feature path was exercised, while returning no evdev events.

## Dependencies

- Relative `.base` supplies `UHIDTestDevice`, `BaseTestCase.TestUhid`, event assertion helpers, and UHID lifecycle.
- `hidtools.hid` supplies descriptor-driven report creation and `RangeError`.
- `hidtools.util` supplies `to_twos_comp()` for `fake_report()` and `BusType` for Mi mouse USB identity.
- `libevdev` supplies input event constants, evdev capability checks, and state access.
- `pytest` supplies `raises()` and `skip()`.
- Python `logging` creates the `hidtools.test.mouse` logger.

## Integration Points

The file bridges three layers: hid-tools Python descriptor serialization, the kernel UHID/HID parser and input stack, and python-libevdev event observation. The device classes are local test fixtures but form a reusable support surface for subclasses within the same file.

High-resolution wheel tests integrate with kernel feature-report negotiation: the kernel must parse Resolution Multiplier feature items, send SET_REPORT to the UHID device, and then scale wheel events correctly. `MIDongleMIWirelessMouse` tests integration with multi-report devices by overriding `event()` to send two reports and overriding `assertInputEvents()` to tolerate an extra `SYN_REPORT` frame.

`BadReportDescriptorMouse` is an integration stress case for HID parser and usbhid/uhid behavior when feature sizes are invalid or zero. It deliberately suppresses normal evdev assumptions because the descriptor creates no input node.

## Risks

- High-resolution wheel expectations are kernel-version and capability sensitive; tests use capability checks and skips, but environment differences still affect coverage.
- Multipliers are hardcoded in Python comments and callbacks rather than derived from descriptors, so descriptor edits must be mirrored in `set_feature_report`, `wheel_multiplier`, and `hwheel_multiplier` expectations.
- Some expected high-resolution event values use division such as `120 / mult`, which produces Python floats; this relies on libevdev/event comparison accepting the resulting values as intended.
- The Mi mouse override allows multiple sync frames, so assertion changes in the base class can affect multi-report behavior.
- `BadReportDescriptorMouse.get_evdev()` intentionally returns a string sentinel to avoid normal base assumptions; broad harness changes may accidentally break this special case.
- The libevdev compatibility alias for missing high-resolution constants can hide differences in older bindings while still depending on kernel support for real events.

## Test/Build Signals

- Primary pytest classes are `TestSimpleMouse`, `TestWheelMouse`, `TestTwoWheelMouse`, `TestResolutionMultiplierMouse`, `TestBadResolutionMultiplierMouse`, `TestResolutionMultiplierHWheelMouse`, `TestMiMouse`, and `TestBadReportDescriptorMouse`.
- Expected basic signals include `BTN_LEFT`, `BTN_RIGHT`, `BTN_MIDDLE`, `REL_X`, and `REL_Y`.
- Wheel signals include `REL_WHEEL`, `REL_HWHEEL`, `REL_WHEEL_HI_RES`, and `REL_HWHEEL_HI_RES`, with 120 high-resolution units per coarse wheel click.
- Descriptor serialization signal: `TestSimpleMouse.test_rdesc()` validates generated bytes and expects `hidtools.hid.RangeError` for out-of-range movement.
- Useful focused command from the selftests HID environment: `pytest tools/testing/selftests/hid/tests/test_mouse.py`.
- Runtime prerequisites include UHID access, hid-tools Python modules, python-libevdev, pytest, and a kernel with the HID/input behavior under test.
