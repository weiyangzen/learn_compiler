# Research: sources/linux/drivers/iio/Kconfig

## Purpose
This Kconfig file defines the top-level Industrial I/O subsystem menu. It enables the IIO core, optional core framework features such as buffers, triggers, configfs support, software devices/triggers, triggered events, backend aggregation, and then includes all IIO device-class submenus.

## Important APIs/Data Structures
- `menuconfig IIO` gates the whole IIO subsystem and provides the user-visible subsystem prompt.
- `config IIO_BUFFER` enables core buffered data acquisition and selects `DMA_SHARED_BUFFER`.
- `config IIO_CONFIGFS`, `IIO_SW_DEVICE`, and `IIO_SW_TRIGGER` provide configfs-backed software device/trigger infrastructure.
- `config IIO_TRIGGER` enables triggered sampling support, with `IIO_CONSUMERS_PER_TRIGGER` setting a configurable maximum trigger fan-out.
- `config IIO_TRIGGERED_EVENT` selects trigger support for triggered events.
- `config IIO_BACKEND` describes the backend aggregation framework for complex frontend/backend IIO devices.
- `source` directives pull in accelerometer, ADC, DAC, gyro, light, pressure, trigger, and other IIO category Kconfigs.

## Control Flow
Kconfig evaluation first exposes `IIO` as the parent symbol. If selected, the file presents core feature options and conditionally includes buffer and trigger-specific menus. It then sources each device category Kconfig, making category drivers visible only inside the active IIO menu. Trigger driver Kconfig is included only when `IIO_TRIGGER` is enabled.

## Dependencies
- Kconfig language and kernel build configuration.
- `CONFIGFS_FS` for configfs-backed IIO features.
- `DMA_SHARED_BUFFER` for buffer support.
- Subordinate Kconfig files under `drivers/iio/*/Kconfig`, including the accelerometer Kconfig in this work item.

## Integration Points
- Controls which IIO core objects are compiled by `drivers/iio/Makefile`.
- Provides shared symbols selected by individual drivers, such as buffer and trigger support.
- Creates the parent configuration scope for all IIO device-class drivers.

## Risks
- Changing parent dependencies can hide large groups of drivers or cause unmet selected-symbol combinations.
- `select` usage for core helpers bypasses dependency prompts, so selected symbols must remain safe when pulled in indirectly by drivers.
- Trigger and buffer options affect ABI-visible IIO features and driver probe behavior.

## Test/Build Signals
- `make menuconfig` or `scripts/config` should show `Industrial I/O support` and nested IIO menus.
- Build output should include `industrialio.o` and selected optional core objects when the corresponding symbols are enabled.
- Driver Kconfig entries under `drivers/iio/accel/Kconfig` should appear only when `IIO` is active.
