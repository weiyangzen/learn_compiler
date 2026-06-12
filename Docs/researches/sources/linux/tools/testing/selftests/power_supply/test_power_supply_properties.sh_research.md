# Research: sources/linux/tools/testing/selftests/power_supply/test_power_supply_properties.sh

## Purpose
Validates the power-supply userspace ABI by checking standard sysfs property files and matching `uevent` lines for each selected power supply.

## Important APIs/Data Structures
Defines `count_tests`, sources KTAP helpers and `helpers.sh`, iterates `DEVNAME`, and invokes sysfs/uevent validators for type, status, capacity, model, technology, scope, voltage/current/charge/power/energy properties.

## Control Flow
The script prints a KTAP header, discovers all supplies or accepts one device argument, sets a plan based on 33 checks per device, verifies device existence, then runs mandatory and optional property checks before `ktap_finished`.

## Dependencies
Depends on `/sys/class/power_supply`, POSIX shell tools, `ktap_helpers.sh`, and the local helper functions.

## Integration Points
Runs as the sole `TEST_PROGS` entry from the directory Makefile and reports ABI compliance to kselftest dashboards.

## Risks
The hard-coded plan must be updated when checks change; one duplicate `energy_full_design` check affects the expected count. Range policy intentionally catches common unit mistakes but may be too narrow for unusual supplies.

## Test/Build Signals
Passing output is complete KTAP with the planned number of results. Failures identify missing mandatory files, invalid uevent content, invalid enum values, or numeric ranges outside expected bounds.
