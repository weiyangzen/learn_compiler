# Research: sources/linux/tools/testing/selftests/hid/hid-tablet.sh

## Purpose
Wrapper for tablet HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_tablet.py`.

## Control Flow
Delegates to the common hid-tools runner.

## Dependencies
Requires common runner and tablet target test.

## Integration Points
HID `TEST_PROGS` entry.

## Risks
Assumes execution from the HID selftest directory.

## Test/Build Signals
Result is provided by `run-hid-tools-tests.sh`.
