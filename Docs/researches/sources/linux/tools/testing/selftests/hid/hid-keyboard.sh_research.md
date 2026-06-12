# Research: sources/linux/tools/testing/selftests/hid/hid-keyboard.sh

## Purpose
Wrapper for generic keyboard HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_keyboard.py`.

## Control Flow
Delegates to the common hid-tools runner.

## Dependencies
Requires common runner and `test_keyboard.py`.

## Integration Points
HID `TEST_PROGS` entry.

## Risks
Relative runner path must be valid.

## Test/Build Signals
Result comes from the shared runner.
