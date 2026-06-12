# Research: sources/linux/sound/soc/codecs/adau1781-spi.c

## Purpose
Provides the SPI bus binding for ADAU1381/ADAU1781 codecs, including the hardware sequence needed to switch the device into SPI control mode.

## Important APIs/Data Structures
`adau1781_spi_switch_mode()` performs three dummy `spi_w8r8()` reads to toggle CLATCH low. `adau1781_spi_probe()` adjusts `adau1781_regmap_config` for 24-bit register framing, read flag `0x1`, and 8-bit values before calling `adau1781_probe()`. SPI and OF match tables cover `adau1381` and `adau1781`.

## Control Flow
The SPI driver probes by reading the SPI device ID, rejecting missing IDs, creating a SPI regmap, then calling the shared codec probe with the SPI mode-switch callback. Remove delegates clock cleanup to `adau17x1_remove()`.

## Dependencies
Depends on Linux SPI, module/device-table, regmap, ASoC, and local `adau1781.h`/ADAU17x1 symbols.

## Integration Points
Connects SPI modalias and OF compatible devices to the common ADAU1781 component, preserving bus-specific register addressing and mode-switch handling.

## Risks
The SPI control-mode entry sequence assumes three dummy reads are harmless and sufficient. Probe requires `spi_get_device_id()`; missing ID data leads to `-EINVAL` even if OF matched. Regmap framing must stay aligned with the device's SPI protocol.

## Test/Build Signals
Build should produce a SPI module with `module_spi_driver()` and link common symbols. Runtime smoke signals include successful dummy reads, regmap creation, component registration, and cleanup through common remove.
