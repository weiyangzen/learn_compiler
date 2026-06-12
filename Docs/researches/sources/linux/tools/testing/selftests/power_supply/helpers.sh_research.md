# Research: sources/linux/tools/testing/selftests/power_supply/helpers.sh

## Purpose
Provides reusable KTAP-oriented helpers for validating power-supply sysfs files and uevent properties under `/sys/class/power_supply`.

## Important APIs/Data Structures
Defines `calc`, `test_sysfs_prop`, `to_human_readable_unit`, `_check_sysfs_prop_available`, optional sysfs validators for existence/ranges/lists, `dump_file`, and `test_uevent_prop` wrappers. Shared globals are `SYSFS_SUPPLIES` and caller-provided `DEVNAME`.

## Control Flow
Each validator builds a per-device test name, checks file availability, reads sysfs data, compares literal/range/list expectations, prints diagnostic messages, and reports pass/fail/skip through KTAP helper functions.

## Dependencies
Depends on POSIX shell, `awk`, `grep`, `cat`, sysfs power-supply files, and KTAP helpers sourced by the caller.

## Integration Points
Sourced by `test_power_supply_properties.sh` to keep policy checks separate from the device iteration loop.

## Risks
Numeric checks assume integer sysfs contents. List parsing depends on comma-separated values without embedded commas. A failed read is treated as a failed test, not a skip, so transient sysfs errors are visible.

## Test/Build Signals
No direct build step. Runtime quality is visible through KTAP lines and diagnostic messages for reported values, out-of-range data, missing properties, or uevent dumps.
