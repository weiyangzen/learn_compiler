# Research: sources/linux/tools/testing/selftests/hid/hid-gamepad.sh

## Purpose
Wrapper that selects gamepad HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_gamepad.py`.

## Control Flow
Runs the shared hid-tools test launcher with the target set.

## Dependencies
Requires `run-hid-tools-tests.sh` and `test_gamepad.py`.

## Integration Points
HID kselftest program wrapper.

## Risks
No local error handling beyond delegated runner.

## Test/Build Signals
Pass/fail/skip behavior is emitted by the shared runner.
