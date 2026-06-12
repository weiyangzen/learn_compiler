# Research: sources/linux/drivers/staging/iio/Kconfig

## Purpose
This Kconfig file defines the top-level menu for staging Industrial I/O drivers. It gates the staging IIO subtree behind the main `IIO` subsystem and sources category-specific Kconfig files.

## Important APIs/Data Structures
The key symbol is not a config option but a `menu "IIO staging drivers"` with `depends on IIO`. It sources `accel`, `adc`, `addac`, `frequency`, and `impedance-analyzer` Kconfig fragments.

## Control Flow
Kconfig evaluation enters this menu only when `IIO` is enabled. The sourced child files then contribute their individual driver symbols to the kernel configuration.

## Dependencies
The only direct dependency is `IIO`. Child files add bus and feature dependencies such as SPI, I2C, GPIO, and IIO buffer support.

## Integration Points
This file integrates the staging IIO drivers into the kernel configuration hierarchy under `drivers/staging/iio`.

## Risks
If a child Kconfig path is renamed without updating this file, an entire driver category disappears from configuration. The broad top-level dependency means no staging IIO symbol is visible when core IIO is disabled.

## Test/Build Signals
Signals include `menuconfig` showing "IIO staging drivers" when `IIO=y/m`, and child symbols being reachable through the sourced Kconfig files.
