# Research: sources/linux/drivers/net/dsa/microchip/ksz_spi.c

## Purpose
`ksz_spi.c` is the SPI bus frontend for the Microchip KSZ DSA switch driver. It selects the correct SPI register protocol for the matched chip, creates 8/16/32-bit regmaps, configures the SPI mode, and hands the device to the common switch registration layer.

## Important APIs/Data Structures
- `KSZ_REGMAP_TABLE()` instantiations create regmap configs for KSZ8795-style, KSZ8863-style, and KSZ9477-style SPI command formats.
- `KSZ8463_REGMAP_TABLE()` creates custom regmap configs using `ksz8463_spi_read()` and `ksz8463_spi_write()` because KSZ8463 uses a different byte-lane command format.
- `ksz8463_reg()` converts logical register/size into KSZ8463 SPI command lane bits.
- `ksz_spi_probe()`, `ksz_spi_remove()`, and `ksz_spi_shutdown()` bridge the SPI driver core to `ksz_switch_alloc()`, `ksz_switch_register()`, `ksz_switch_remove()`, and `ksz_switch_shutdown()`.
- `ksz_dt_ids[]` maps OF compatibles to `ksz_switch_chips[]` entries; `ksz_spi_ids[]` provides SPI modalias names.
- `ksz_spi_pm_ops` delegates suspend/resume to common switch PM wrappers.

## Control Flow
Probe allocates a common `ksz_device`, obtains the chip data from OF match data, seeds `dev->chip_id`, selects the regmap configuration family, and initializes all three regmap widths with `devm_regmap_init_spi()`. It copies platform data if present, forces `SPI_MODE_3`, stores the SPI IRQ in `dev->irq`, and calls `ksz_switch_register()`. On success, it stores the driver data.

Remove retrieves the stored `ksz_device` and calls `ksz_switch_remove()`. Shutdown calls `ksz_switch_shutdown()` and clears driver data. PM suspend/resume flows through common DSA switch suspend/resume.

KSZ8463 custom read/write builds a big-endian SPI command while handling register value endian conversion on big-endian hosts.

## Dependencies
- Linux SPI, regmap, module, delay, unaligned access, and device matching infrastructure.
- Shared `ksz_common.h` for regmap table macros, chip metadata, lifecycle APIs, and regmap locking.
- `ksz_switch_chips[]` exported by `ksz_common.c`.

## Integration Points
- This file is the entry point for OF compatibles such as `microchip,ksz8795`, `microchip,ksz9477`, `microchip,lan9374`, and `microchip,lan9646`.
- Common code relies on the three regmaps in `dev->regmap[]` being initialized before chip detection and setup.
- The SPI IRQ becomes the common switch IRQ root used by global, port, PHY, and PTP interrupt setup.

## Risks
- Regmap selection depends on the compatible-provided chip data before hardware detection; an incorrect compatible can choose an incompatible SPI command format before `ksz_check_device_id()` has a chance to reject the device.
- SPI mode is forced to mode 3; boards or controllers that cannot support it will fail setup.
- KSZ8463 endian and lane-selection logic is specialized and sensitive to register size.
- OF and SPI ID tables must stay synchronized with `ksz_switch_chips[]` and common detection support.
- Probe initializes regmaps before calling `spi_setup()`, so controller constraints must still be compatible with the default SPI device state.

## Test/Build Signals
- Build validates regmap callback signatures and match-table references.
- Probe should create all three regmaps and then log the detected switch from common registration.
- Hardware smoke tests should read chip ID, access 8/16/32-bit registers, service IRQs, and remove/shutdown cleanly for at least one chip in each SPI protocol family.
