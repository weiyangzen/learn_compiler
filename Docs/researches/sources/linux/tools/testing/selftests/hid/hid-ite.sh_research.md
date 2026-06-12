# Research: sources/linux/tools/testing/selftests/hid/hid-ite.sh

## Purpose
Wrapper for ITE keyboard HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_ite_keyboard.py`.

## Control Flow
Delegates to `bash ./run-hid-tools-tests.sh`.

## Dependencies
Requires shared runner and target Python test.

## Integration Points
Listed as a HID test program.

## Risks
Assumes target file naming remains stable.

## Test/Build Signals
Shared runner determines result.
