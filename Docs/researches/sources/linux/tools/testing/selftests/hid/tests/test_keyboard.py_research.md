# Research: sources/linux/tools/testing/selftests/hid/tests/test_keyboard.py

## Purpose

This file defines reusable UHID keyboard device models and pytest cases for Linux HID keyboard input handling. It covers plain bitmap keyboards, boot-style array keyboards, LED-capable descriptors, and a Primax descriptor edge case where the Usage Page is declared after local usages.

The tests verify that synthesized HID keyboard reports produce the expected libevdev key events, maintain pressed-key state correctly across reports, handle modifiers, and expose array-key rollover behavior.

## Important APIs/Data Structures

- `InvalidHIDCommunication` is defined but not used in this file; it is a local exception placeholder matching patterns in other HID tests.
- `KeyboardData` is an empty object used as a dynamic container for fields consumed by `UHIDTestDevice.create_report()`.
- `BaseKeyboard(base.UHIDTestDevice)` stores `self.keystates` and provides:
  - `_update_key_state(keys)` to preserve current pressed keys, mark omitted keys as released, and remove stale released keys on the next update.
  - `_create_report_data()` to convert key names into lower-case attribute names on `KeyboardData`.
  - `create_array_report(keys, reportID=None, application=None)` to update state and ask the base HID helper to encode a report.
  - `event(keys, reportID=None, application=None)` to send the report through `call_input_event()`.
- `PlainKeyboard` has report ID 1 and a bitmap-style descriptor with modifier bits plus 152 one-bit key usages.
- `ArrayKeyboard` has modifier bits plus a six-entry 8-bit key array. Its `_create_report_data()` separates modifiers from ordinary keys using `hidtools.hut.HUT` and emits six `ErrorRollOver` entries when more than six non-modifier keys are pressed.
- `LEDKeyboard` extends the array descriptor with LED output fields.
- `PrimaxKeyboard` models a descriptor ordering quirk where local usages are defined before the keyboard Usage Page that applies to the input main item.
- `BaseTest.TestKeyboard` is a reusable nested test class for common keyboard behavior.

## Control Flow

Each concrete pytest class implements `create_device()` to return one keyboard model. The inherited `base.BaseTestCase.TestUhid` fixture creates the virtual UHID device, then each test sends reports through `uhdev.event(...)`.

For normal key tests, `event()` updates `keystates`, creates a `KeyboardData` object, serializes it using the descriptor-aware base helper, and injects it into UHID. The tests call `uhdev.next_sync_events()` and compare resulting libevdev events against expected `EV_KEY` changes plus `syn_event`. They also inspect `evdev.value[...]` for persistent state after key presses and releases.

`TestPlainKeyboard.test_10_keys()` verifies that the bitmap descriptor supports ten simultaneous number keys and releases all of them. `TestArrayKeyboard.test_10_keys()` first verifies six simultaneous keys, then sends ten keys to trigger array-keyboard `ErrorRollOver`; it expects no events for the rollover report, then verifies release of the prior six keys.

## Dependencies

- Relative `.base` provides `UHIDTestDevice`, `BaseTestCase.TestUhid`, event assertions, debug helpers, and UHID lifecycle.
- `hidtools.hid` is imported for the hid-tools package side effects/API namespace used by the test environment.
- `hidtools.hut.HUT` is accessed through `hidtools.hid` imports to map human-readable key names to HID keyboard usages.
- `libevdev` supplies expected input event constants and current evdev state access.
- Python `logging` creates the `hidtools.test.keyboard` logger.

## Integration Points

The keyboard model classes are reused by other HID tests, notably `test_ite_keyboard.py`, which imports `ArrayKeyboard` and `TestArrayKeyboard`. The `event()` and `create_array_report()` helpers are therefore part of the local test support surface, not just implementation details for this file.

The file integrates hid-tools descriptor encoding with kernel UHID input decoding: the same descriptor must be understood by the report creation helper and by the kernel HID parser. Human-readable key strings such as `"a and A"`, `"Spacebar"`, and `"LeftControl"` depend on HID Usage Table naming.

## Risks

- `_update_key_state()` intentionally keeps a one-report memory of released keys; changing that state machine can alter release report generation.
- `ArrayKeyboard._create_report_data()` depends on key names resolving in `hidtools.hut.HUT[0x07].from_name`; naming changes in hid-tools can break tests without kernel changes.
- The six-key rollover behavior is modeled in the test device, so descriptor or helper changes can mask or create rollover failures.
- `PrimaxKeyboard` exists to protect a subtle HID parser ordering rule; descriptor cleanup that reorders Usage Page and Usage items may remove the regression coverage.
- The nested base test class pattern means subclasses inherit multiple tests; failures in concrete classes may originate from common test logic rather than the descriptor itself.

## Test/Build Signals

- Primary signals are pytest cases in `TestPlainKeyboard`, `TestArrayKeyboard`, `TestLEDKeyboard`, and `TestPrimaxKeyboard`.
- Expected event families include `KEY_A`, `KEY_Q`, `KEY_C`, `KEY_SPACE`, `KEY_LEFTCTRL`, `KEY_LEFTSHIFT`, `KEY_EQUAL`, and number-row key events.
- `TestArrayKeyboard.test_10_keys()` expects an empty event list during `ErrorRollOver`, which is a distinctive signal.
- Useful focused command from the selftests HID environment: `pytest tools/testing/selftests/hid/tests/test_keyboard.py`.
- Runtime prerequisites include UHID access, hid-tools Python modules, and python-libevdev.
