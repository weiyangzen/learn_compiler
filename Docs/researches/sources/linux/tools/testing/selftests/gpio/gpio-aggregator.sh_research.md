# Research: sources/linux/tools/testing/selftests/gpio/gpio-aggregator.sh

## Purpose
Comprehensive GPIO aggregator selftest covering configfs/sysfs creation, configuration mutability, deferred probe, module unload, forwarding behavior, and race stress.

## Important APIs/Data Structures
Uses configfs paths for `gpio-sim` and `gpio-aggregator`, sysfs driver path `new_device/delete_device`, helper binaries `gpio-chip-info`, `gpio-line-name`, and `gpio-mockup-cdev`, plus many `sim_*` and `agg_*` shell helpers.

## Control Flow
Loads modules, verifies configfs, creates simulated backend chips, then runs numbered scenarios for aggregator lifecycle, online/offline configuration rules, sysfs-created aggregators, module unload constraints, forwarded value/config behavior, and a new/delete versus load/unload race loop.

## Dependencies
Requires root, `gpio-sim`, `gpio-aggregator`, mounted configfs, GPIO character devices, and helper binaries.

## Integration Points
One of the GPIO `TEST_PROGS`; relies on C helpers built by the GPIO Makefile.

## Risks
Mutates kernel modules and configfs extensively. Race stress loops can be noisy, and sleeps are used for deferred probe and cdev propagation.

## Test/Build Signals
Prints numbered progress and ends with `GPIO gpio-aggregator test PASS`; `fail` exits `1`, `skip` exits `4`.
