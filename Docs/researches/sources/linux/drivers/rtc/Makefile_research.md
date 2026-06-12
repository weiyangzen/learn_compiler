# Research: sources/linux/drivers/rtc/Makefile

## Purpose
This Makefile maps RTC Kconfig symbols to built objects. It builds the RTC core, optional core interface pieces, library objects, KUnit tests, and the large set of hardware-specific RTC driver modules.

## Important APIs and data structures
The important build variables are `obj-$(CONFIG_...)` and `rtc-core-y` or `rtc-core-$(CONFIG_...)`. `rtc-core-y` includes `class.o` and `interface.o`, while optional core pieces add `nvmem.o`, `dev.o`, `proc.o`, and `sysfs.o`. `ccflags-$(CONFIG_RTC_DEBUG)` adds `-DDEBUG` for debug builds.

## Control flow
Kbuild reads the Makefile after Kconfig selects symbols. Enabled boolean or tristate symbols add objects to built-in or module lists. The core composite object `rtc-core.o` is assembled from mandatory and optional RTC core components. Driver object entries are kept ordered and keyed to their matching `RTC_DRV_*` symbols.

## Dependencies
Dependencies are not enforced here directly; they are expected to be declared in `Kconfig`. This file depends on Kbuild semantics for composite objects, tristate expansion, and `ccflags-*` handling.

## Integration points
The Makefile connects `drivers/rtc/Kconfig` selections to actual compilation. `class.c` and `dev.c` from this work item are included through `rtc-core-y` and `rtc-core-$(CONFIG_RTC_INTF_DEV)` respectively. Individual driver entries produce modules with names matching the object stem, such as `rtc-ds1307.o`.

## Risks
Missing or mismatched Kconfig-to-object entries produce silently unavailable drivers or build failures. The ordered driver list is large, so adding entries in the wrong place can violate local maintenance expectations. Optional core files must match the C code's conditional references, such as `rtc_dev_init()` being compiled when the dev interface is selected.

## Test and build signals
Signals include successful `make drivers/rtc/` for representative configs, expected module names from selected `RTC_DRV_*` symbols, `rtc-core.o` including the correct optional interface objects, and debug builds showing `-DDEBUG` when `CONFIG_RTC_DEBUG` is enabled.
