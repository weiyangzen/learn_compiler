# Research: sources/linux/drivers/iio/humidity/Makefile

## Purpose
This Makefile maps humidity sensor Kconfig symbols to kernel objects and composes the multi-file HTS221 core module.

## Important APIs/Data Structures
- `obj-$(CONFIG_...)` lines build each single-file driver module.
- `hts221-y := hts221_core.o hts221_buffer.o` combines the HTS221 shared core and buffer implementation.
- `ccflags-y` adds the HID sensor common include directory for `hid-sensor-humidity.c`.

## Control Flow
Kbuild includes each object when its config evaluates to built-in or module. HTS221 transport objects are separate from the `hts221.o` core object, allowing bus front ends to import the shared namespace.

## Dependencies
Depends on the config symbols declared in the humidity Kconfig file and on kbuild support for composite objects.

## Integration Points
Connects source files to module names documented in Kconfig. The HID include path integrates with `drivers/iio/common/hid-sensors`.

## Risks
The HTS221 split requires core and transport configs to stay aligned; missing `hts221.o` while building a transport would fail at link/load time. Include path changes in common HID sensor code would break the HID humidity build.

## Test/Build Signals
`make M=drivers/iio/humidity` or kernel allmodconfig should produce the expected modules: single-file drivers plus `hts221`, `hts221_i2c`, and `hts221_spi` when selected.
