# Research: sources/linux/tools/testing/selftests/hid/hid-core.sh

## Purpose
Wrapper that selects core HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_hid_core.py` and invokes `run-hid-tools-tests.sh`.

## Control Flow
Delegates immediately to the common runner after setting target.

## Dependencies
Requires the common runner and `test_hid_core.py`.

## Integration Points
HID `TEST_PROGS` entry.

## Risks
Relative path execution is required.

## Test/Build Signals
Runner output/exit code provide the test signal.
