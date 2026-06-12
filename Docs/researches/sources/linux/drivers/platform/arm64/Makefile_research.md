# Research: sources/linux/drivers/platform/arm64/Makefile

## Purpose
This Makefile maps ARM64 platform EC Kconfig symbols to their object files.

## Important APIs/Data Structures
It contains four direct object assignments: `EC_ACER_ASPIRE1` builds `acer-aspire1-ec.o`, `EC_HUAWEI_GAOKUN` builds `huawei-gaokun-ec.o`, `EC_LENOVO_YOGA_C630` builds `lenovo-yoga-c630.o`, and `EC_LENOVO_THINKPAD_T14S` builds `lenovo-thinkpad-t14s.o`.

## Control Flow
Kbuild includes this file only when `CONFIG_ARM64_PLATFORM_DEVICES` causes the parent platform Makefile to descend into `arm64/`. Each enabled tristate compiles either built-in or modular output according to its Kconfig value.

## Dependencies
Dependencies are declared in `drivers/platform/arm64/Kconfig`; this Makefile assumes those symbols are valid and does not perform additional gating.

## Integration Points
This is the build link between the arm64 Kconfig options and the four EC drivers researched in this group.

## Risks
Object names must match source filenames. If a source file is renamed or split without updating this file, the selected Kconfig symbol will fail to build or silently omit intended code.

## Test/Build Signals
Targeted builds with each `CONFIG_EC_*` option set to `m` or `y` validate the mapping. A successful `make M=drivers/platform/arm64` under a compatible configuration is the direct build signal.
