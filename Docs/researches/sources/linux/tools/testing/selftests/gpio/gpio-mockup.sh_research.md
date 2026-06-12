# Research: sources/linux/tools/testing/selftests/gpio/gpio-mockup.sh

## Purpose
Tests the `gpio-mockup` kernel module across dynamic/manual GPIO ranges, line reads/writes, active-low behavior, optional bias, random lines, and error handling.

## Important APIs/Data Structures
Uses debugfs path for gpio-mockup, helper `gpio-mockup-cdev`, optional sysfs override, globals for chip/offset/mock_line, and functions `test_line`, `test_no_line`, and `insmod_test`.

## Control Flow
Checks root/debugfs, selects cdev v2, cdev v1, or sysfs backend, removes existing module, loads gpio-mockup with range parameters, discovers gpiochips, tests fence-post and optional random lines, verifies missing lines, and unloads module after each scenario.

## Dependencies
Requires root, debugfs, `gpio-mockup` module, helper binaries, and optionally GPIO sysfs ABI.

## Integration Points
GPIO `TEST_PROGS` entry; `gpio-mockup-sysfs.sh` can override line operations.

## Risks
Full tests skip if physical `/dev/gpiochip0` exists. Uses sleeps and background helper processes to hold output lines.

## Test/Build Signals
Progress sections end with `GPIO gpio-mockup test PASS`; failures exit `1`, skips exit `4`.
