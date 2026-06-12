# Research: sources/linux/drivers/iio/orientation/Makefile

## Purpose
Maps orientation sensor Kconfig symbols to driver objects.

## Important APIs/Data Structures
Build rules compile `hid-sensor-incl-3d.o` for `CONFIG_HID_SENSOR_INCLINOMETER_3D` and `hid-sensor-rotation.o` for `CONFIG_HID_SENSOR_DEVICE_ROTATION`.

## Control Flow
No runtime control flow. Kbuild includes objects based on configured symbols.

## Dependencies
Depends on symbols from the adjacent Kconfig file and the IIO/HID sensor common infrastructure selected there.

## Integration Points
Connects the two HID orientation source files to kernel and module builds.

## Risks
Ordering guidance says new entries should remain alphabetical.

## Test/Build Signals
Module builds should emit `hid-sensor-incl-3d.ko` and/or `hid-sensor-rotation.ko` when their Kconfig options are set to `m`.
