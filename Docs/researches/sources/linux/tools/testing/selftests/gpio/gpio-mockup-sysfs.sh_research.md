# Research: sources/linux/tools/testing/selftests/gpio/gpio-mockup-sysfs.sh

## Purpose
Overrides `gpio-mockup.sh` line helpers to exercise the deprecated GPIO sysfs ABI.

## Important APIs/Data Structures
Defines `GPIO_SYSFS`, `PLATFORM_SYSFS`, state variables `sysfs_nr` and `sysfs_ldir`, and replacement functions `find_sysfs_nr`, `acquire_line`, `get_line`, `set_line`, and `release_line`.

## Control Flow
Locates the sysfs GPIO number for the current mockup chip/offset, exports it, sets active-low/direction/value files based on requested options, reads value, and unexports during cleanup.

## Dependencies
Requires sysfs mounted, `CONFIG_GPIO_SYSFS`, and globals/functions from the parent `gpio-mockup.sh`.

## Integration Points
Sourced by `gpio-mockup.sh -t sysfs` to swap the backend implementation.

## Risks
Deprecated ABI may be disabled. Uses global parent variables `chip` and `offset`, so it is tightly coupled to the parent script.

## Test/Build Signals
Skip exits if sysfs or GPIO sysfs ABI is unavailable; parent assertions validate behavior.
