# Research: sources/linux/tools/testing/selftests/hid/hid-mouse.sh

## Purpose
Wrapper for mouse HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_mouse.py`.

## Control Flow
Sets target and invokes the shared hid-tools runner.

## Dependencies
Requires common runner and target Python test.

## Integration Points
HID kselftest wrapper.

## Risks
No standalone validation of target existence.

## Test/Build Signals
Runner output and exit code are authoritative.
