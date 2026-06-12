# Research: sources/linux/tools/testing/selftests/hid/hid-apple.sh

## Purpose
Wrapper that selects the Apple keyboard hid-tools test target.

## Important APIs/Data Structures
Exports `TARGET=test_apple_keyboard.py` and runs `bash ./run-hid-tools-tests.sh`.

## Control Flow
Sets the target environment variable, then delegates all work to the shared hid-tools runner.

## Dependencies
Requires `run-hid-tools-tests.sh` and the referenced Python test file in the installed HID test files.

## Integration Points
Listed in HID `TEST_PROGS`.

## Risks
Assumes execution from the HID selftest directory.

## Test/Build Signals
Exit status and output come from the shared hid-tools runner.
