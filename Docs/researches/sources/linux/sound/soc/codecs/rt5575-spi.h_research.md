# Research: sources/linux/sound/soc/codecs/rt5575-spi.h

## Purpose

`rt5575-spi.h` declares the optional SPI helper interface for RT5575 firmware loading and provides disabled-configuration stubs when `CONFIG_SND_SOC_RT5575_SPI` is not enabled.

## Important APIs and Data Structures

When SPI support is enabled, the header declares `rt5575_spi_get_device(struct device *dev)` and `rt5575_spi_fw_load(struct spi_device *spi)`. When disabled, inline stubs return `NULL` and `-EINVAL`, respectively. There are no data structures in this header.

## Control Flow

The header has no runtime flow beyond the inline stubs. It lets `rt5575.c` compile in both SPI-enabled and SPI-disabled builds while still enforcing that SPI boot mode cannot proceed without the SPI implementation.

## Dependencies

The declarations rely on `struct device` and `struct spi_device` declarations from included kernel headers in the C files. The behavior is controlled by the Kconfig symbol `CONFIG_SND_SOC_RT5575_SPI`.

## Integration Points

`rt5575.c` calls the helpers from its firmware-loading path. `rt5575-spi.c` provides the enabled implementations. The stubs are part of the driver's build-time integration with optional SPI firmware transport.

## Risks

The disabled stubs intentionally fail, so SPI-boot hardware requires the Kconfig option. The header does not own firmware names or protocol constants, so API users only see the high-level load operation and cannot validate partial progress.

## Test and Build Signals

Two build configurations matter: with SPI enabled, the declarations must link to `rt5575-spi.c`; with SPI disabled, `rt5575.c` must compile and reject SPI boot mode cleanly. Runtime testing should confirm the disabled path logs the missing config and the enabled path obtains an SPI device and loads firmware.
