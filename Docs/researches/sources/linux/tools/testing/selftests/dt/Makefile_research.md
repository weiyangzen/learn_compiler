# Research: sources/linux/tools/testing/selftests/dt/Makefile

## Purpose
Build rules for Devicetree unprobed-device selftest assets.

## Important APIs/Data Structures
Detects `python3`, sets `TEST_PROGS`, generates `compatible_list` with `scripts/dtc/dt-extract-compatibles`, installs `compatible_ignore_list`, and includes `../lib.mk`.

## Control Flow
When Python is available, kselftest builds a generated list of compatibles from the source tree and stages the shell test and ignore list. Without Python it emits a warning target and the test is skipped.

## Dependencies
Requires Python 3 and the kernel source tree's dtc helper script for generated data.

## Integration Points
Supplies runtime data consumed by `test_unprobed_devices.sh`.

## Risks
Generated compatible coverage depends on the source tree being available and matching the running kernel reasonably well.

## Test/Build Signals
Build success creates `compatible_list`; missing Python produces the no-py3 warning path.
