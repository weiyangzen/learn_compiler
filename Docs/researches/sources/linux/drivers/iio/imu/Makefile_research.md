# Research: sources/linux/drivers/iio/imu/Makefile

## Purpose
This Makefile maps IMU Kconfig symbols to kernel objects, builds the composite ADIS common library, and descends into IMU family subdirectories.

## Important APIs/Data Structures
- `obj-$(CONFIG_ADIS...)` maps ADIS device drivers to object files.
- `adis_lib-y` always includes `adis.o`; conditional entries add `adis_trigger.o` and `adis_buffer.o`.
- `obj-y += .../` descends into BMI, BNO055, InvenSense, SMI330, and ST IMU subdirectories.
- FXOS8700, KMX61, and SMI240 objects are selected by their config symbols.

## Control Flow
Kbuild composes `adis_lib.o` when `CONFIG_IIO_ADIS_LIB` is enabled and conditionally includes buffer/trigger helpers when `CONFIG_IIO_ADIS_LIB_BUFFER` is enabled. Subdirectories are always visited so their own Kconfig-controlled Makefiles choose objects.

## Dependencies
Depends on symbols declared in `drivers/iio/imu/Kconfig` and subdirectory Kconfigs, plus kbuild composite-object semantics.

## Integration Points
Connects ADIS drivers such as `adis16400.o` and `adis16460.o` to the shared `adis_lib.o`. The object layout must match namespace imports in ADIS device drivers.

## Risks
ADIS device drivers can link only if their selected configs also select the shared library. Always-descended subdirectories increase build surface even when specific drivers are disabled.

## Test/Build Signals
Targeted `M=drivers/iio/imu` builds and allmodconfig should produce expected ADIS modules and verify no missing symbols from optional buffer helpers.
