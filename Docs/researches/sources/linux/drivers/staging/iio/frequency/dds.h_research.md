# Research: sources/linux/drivers/staging/iio/frequency/dds.h

## Purpose
This header defines convenience macros for DDS-style IIO sysfs attributes, mainly output frequency, phase, waveform, pin-control, and output-enable controls.

## Important APIs/Data Structures
Macros wrap `IIO_DEVICE_ATTR` and `IIO_CONST_ATTR` to create names such as `out_altvoltageX_frequencyY`, `out_altvoltageX_phaseY`, `out_altvoltageX_outY_wavetype`, and related `_available` or `_scale` attributes.

## Control Flow
There is no runtime control flow. Driver source files expand these macros into static IIO attributes and add them to attribute groups.

## Dependencies
The header assumes the including C file has included IIO sysfs definitions that provide `IIO_DEVICE_ATTR` and `IIO_CONST_ATTR`.

## Integration Points
It is used by `ad9832.c` and `ad9834.c` to keep sysfs naming consistent across DDS drivers.

## Risks
The macros encode legacy/custom sysfs ABI names; changing them would break userspace. The header does not include IIO headers itself, so include ordering matters.

## Test/Build Signals
Build signals include drivers expanding these macros without missing IIO definitions and generated sysfs attributes matching expected DDS names.
