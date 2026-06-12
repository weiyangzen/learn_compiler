# Research: sources/linux/drivers/macintosh/Makefile

## Purpose
This Makefile maps Macintosh platform Kconfig symbols to their implementation objects and subdirectories.

## Important APIs/Data Structures
It uses `obj-$(CONFIG_...)` rules for MacIO, ADB controllers, ADBHID, PMU/CUDA/SMU, backlight, thermal, windfarm, rack meter, and AMS. In this subset, relevant mappings are `CONFIG_INPUT_ADBHID += adbhid.o`, `CONFIG_ADB += adb.o`, `CONFIG_ADB_IOP += adb-iop.o`, and `CONFIG_SENSORS_AMS += ams/`.

## Control Flow
Kbuild includes each object or descends into `ams/` when its Kconfig symbol is selected. Multi-file windfarm groups are built by expanding one config symbol into several objects.

## Dependencies
Dependency correctness comes from `drivers/macintosh/Kconfig`. The Makefile assumes selected objects can see the matching architecture and subsystem headers.

## Integration Points
It integrates the Macintosh driver family into the kernel build and delegates Apple Motion Sensor object composition to `drivers/macintosh/ams/Makefile`.

## Risks
Because many drivers are platform-specific and some share ADB or PMU symbols, Kconfig and Makefile changes must stay synchronized to avoid unresolved externals. Grouped windfarm object lists are sensitive to missing shared helper files.

## Test/Build Signals
Successful builds include `adb.o`, `adb-iop.o`, `adbhid.o`, and the `ams/` subdirectory when their symbols are enabled. Modpost confirms controller symbols referenced by `adb.c` are available only when their configs are set.
