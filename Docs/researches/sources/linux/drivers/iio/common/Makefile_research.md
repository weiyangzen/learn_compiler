# Research: sources/linux/drivers/iio/common/Makefile

## Purpose
This Makefile descends into all IIO common helper subdirectories so their own Kconfig-selected objects can be built.

## Important APIs/Data Structures
There are no runtime APIs. The file uses `obj-y += <subdir>/` entries for `cros_ec_sensors`, `hid-sensors`, `inv_sensors`, `ms_sensors`, `scmi_sensors`, `ssp_sensors`, and `st_sensors`.

## Control Flow
During kernel build, kbuild enters each listed subdirectory unconditionally; each subdirectory Makefile then decides which objects to build from config symbols.

## Dependencies
It depends on the existence of each subdirectory Makefile. It mirrors the Kconfig aggregation in `drivers/iio/common/Kconfig`.

## Integration Points
All common helper modules in this tree rely on this descent point. Parent IIO Makefiles include `common/`, and subordinate Makefiles provide the final `obj-$(CONFIG_...)` rules.

## Risks
Missing a subdirectory prevents its config-selected objects from building even if Kconfig exposes the option. The comment asks new entries to stay alphabetically ordered, so ordering drift is a maintenance signal.

## Test/Build Signals
Build with representative config symbols enabled and check that each selected common helper object is compiled. `make drivers/iio/common/` should descend into all listed directories.
