# Research: sources/linux/drivers/iio/trigger/Makefile

## Purpose
This Makefile maps standalone IIO trigger Kconfig symbols to their implementation objects.

## Important APIs/Data Structures
- `iio-trig-hrtimer.o` is built for `CONFIG_IIO_HRTIMER_TRIGGER`.
- `iio-trig-interrupt.o` is built for `CONFIG_IIO_INTERRUPT_TRIGGER`.
- `stm32-lptimer-trigger.o` and `stm32-timer-trigger.o` are built for STM32 trigger symbols.
- `iio-trig-sysfs.o` and `iio-trig-loop.o` build sysfs and tight-loop triggers.

## Control Flow
There is no runtime control flow. Kbuild includes object files according to selected `obj-*` variables.

## Dependencies
The dependencies are expressed in `Kconfig`; this Makefile assumes the symbols are already valid. The objects then depend on IIO trigger framework APIs, software-trigger APIs for hrtimer/loop, and STM32 MFD headers for STM32 triggers.

## Integration Points
This is the build integration layer between standalone trigger configuration and compiled modules. Object names match the Kconfig help text module names.

## Risks
The comment asks for alphabetical ordering, but `IIO_SYSFS_TRIGGER` appears before `IIO_TIGHTLOOP_TRIGGER` in object order. Renaming objects without matching Kconfig help text can confuse module users.

## Test/Build Signals
Build with every `CONFIG_IIO_*_TRIGGER` set to module and built-in. Successful module generation confirms symbol/object mapping and dependencies are synchronized.
