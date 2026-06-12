# Research: sources/linux/drivers/iio/temperature/Makefile

## Purpose
This Makefile maps IIO temperature sensor Kconfig symbols to object files.

## Important APIs/Data Structures
The file uses standard kbuild `obj-$(CONFIG_...) += file.o` declarations for IQS620AT, LTC2983, HID temperature, Maxim thermocouple, MAX30208, MAX31856, MAX31865, MCP9600, MLX, TMP, and TSYS drivers.

## Control Flow
At build time, kbuild includes each object when its config symbol is `y` or `m`. Single-file drivers are mapped directly to one object file.

## Dependencies
Dependency validation is delegated to `Kconfig`. The Makefile assumes the named source files exist in this directory.

## Integration Points
This file is consumed by the parent IIO build and pairs with `sources/linux/drivers/iio/temperature/Kconfig`. It determines the module object set for the temperature sensor directory.

## Risks
There is a notable mapping where `mlx90635.o` is controlled by `CONFIG_MLX90632` rather than `CONFIG_MLX90635`; if intentional it couples the two builds, and if accidental it prevents independent MLX90635 selection. Other mismatches would cause selected drivers to be omitted or wrong files to compile.

## Test/Build Signals
Build validation should check that each Kconfig symbol produces the expected object or module. For the listed files in this work item, enabling the corresponding symbols should compile `iqs620at-temp.o`, `ltc2983.o`, `hid-sensor-temperature.o`, `maxim_thermocouple.o`, `max30208.o`, `max31856.o`, `max31865.o`, and `mcp9600.o`.
