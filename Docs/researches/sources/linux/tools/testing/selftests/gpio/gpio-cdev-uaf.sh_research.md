# Research: sources/linux/tools/testing/selftests/gpio/gpio-cdev-uaf.sh

## Purpose
Shell driver for GPIO cdev use-after-free helper combinations.

## Important APIs/Data Structures
Defines `fail` and `skip`, loads `gpio-sim`, mounts/verifies configfs, and invokes `gpio-cdev-uaf` for chip, handle, event, and v2 line request modes.

## Control Flow
Prepares prerequisites, then runs numbered access cases for poll/read/ioctl on each fd type and fails immediately on helper failure.

## Dependencies
Requires root-like module/configfs access, `gpio-sim`, and compiled `gpio-cdev-uaf` in the same directory.

## Integration Points
GPIO `TEST_PROGS` entry that orchestrates the C UAF helper.

## Risks
Does not remove gpio-sim module after execution. Repeated helper invocations rely on each helper cleaning its chip.

## Test/Build Signals
Ends with `GPIO gpio-cdev-uaf test PASS`; failures exit `1`, missing prerequisites exit `4`.
