# Research: sources/linux/tools/testing/selftests/hid/hid-sony.sh

## Purpose
Wrapper for Sony HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_sony.py`.

## Control Flow
Runs the shared hid-tools test launcher.

## Dependencies
Requires `run-hid-tools-tests.sh` and `test_sony.py`.

## Integration Points
HID kselftest wrapper.

## Risks
No local setup; all environment handling is delegated.

## Test/Build Signals
Exit status mirrors the shared runner.
