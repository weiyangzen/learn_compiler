# Research: sources/linux/tools/testing/selftests/hid/hid-usb_crash.sh

## Purpose
Wrapper for HID USB crash regression hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_usb_crash.py`.

## Control Flow
Runs the shared hid-tools runner after selecting the target.

## Dependencies
Requires shared runner and USB crash Python test.

## Integration Points
HID `TEST_PROGS` entry.

## Risks
Target-specific prerequisites are handled outside this wrapper.

## Test/Build Signals
Shared runner output and exit code indicate result.
