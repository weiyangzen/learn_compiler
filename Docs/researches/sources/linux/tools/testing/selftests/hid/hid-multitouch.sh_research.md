# Research: sources/linux/tools/testing/selftests/hid/hid-multitouch.sh

## Purpose
Wrapper for multitouch HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_multitouch.py`.

## Control Flow
Delegates to `run-hid-tools-tests.sh`.

## Dependencies
Requires shared runner and multitouch Python test.

## Integration Points
HID `TEST_PROGS` entry.

## Risks
Assumes local working directory and test file layout.

## Test/Build Signals
Shared runner emits result.
