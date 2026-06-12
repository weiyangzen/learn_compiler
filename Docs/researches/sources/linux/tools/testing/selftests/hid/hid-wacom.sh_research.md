# Research: sources/linux/tools/testing/selftests/hid/hid-wacom.sh

## Purpose
Wrapper for Wacom generic HID hid-tools tests.

## Important APIs/Data Structures
Exports `TARGET=test_wacom_generic.py`.

## Control Flow
Delegates to `bash ./run-hid-tools-tests.sh`.

## Dependencies
Requires shared runner and Wacom Python test.

## Integration Points
HID kselftest wrapper.

## Risks
No local prerequisite checks.

## Test/Build Signals
Runner output and exit status provide pass/fail/skip signal.
