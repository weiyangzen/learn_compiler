# Research: sources/linux/tools/testing/selftests/firmware/fw_run_tests.sh

## Purpose
Top-level firmware selftest runner that executes namespace, filesystem, fallback, and upload tests across real or emulated firmware loader configurations.

## Important APIs/Data Structures
Defines `run_tests` plus three configuration functions that set `force_sysfs_fallback` and `ignore_sysfs_fallback`.

## Control Flow
Sources `fw_lib.sh`, loads/checks modules, runs `fw_namespace`, then either runs three proc-controlled configuration scenarios or runs once with the current kernel configuration.

## Dependencies
Requires all firmware helper scripts, `fw_namespace`, test firmware module, and optional firmware proc controls.

## Integration Points
Declared as the firmware `TEST_PROGS` entry point in the Makefile.

## Risks
Changing proc fallback controls between tests means crashes or interrupts can leave policy altered until cleanup in child scripts restores it.

## Test/Build Signals
Success is completion of all invoked scripts; printed configuration banners identify which emulated mode failed.
