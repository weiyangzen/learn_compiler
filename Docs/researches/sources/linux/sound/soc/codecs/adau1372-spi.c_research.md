# Research: sources/linux/sound/soc/codecs/adau1372-spi.c

## Purpose
This file is the SPI transport wrapper for the ADAU1372 codec. It adapts the common regmap config for SPI, performs the required SPI-mode switching sequence, and delegates codec registration to `adau1372_probe()`.

## Important APIs/data structures
`adau1372_spi_switch_mode()` performs three dummy `spi_w8r8(spi, 0x00)` transfers to pull CLATCH low three times and enter SPI mode. `adau1372_spi_probe()` copies `adau1372_regmap_config`, sets `read_flag_mask = 0x1`, creates a managed SPI regmap, and calls the shared probe with the switch-mode callback. `adau1372_spi_id[]` exposes the `adau1372` SPI ID.

## Control flow
SPI probe constructs transport-specific regmap settings and invokes common probe. When the common core powers the chip and needs register access, it can call `switch_mode`, causing the three dummy SPI reads before regcache is enabled/synced and registers are accessed.

## Dependencies
Dependencies are SPI, regmap SPI support, module/device table support, ASoC, and shared declarations in `adau1372.h`.

## Integration points
The wrapper binds SPI devices named `adau1372` and OF matches from `adau1372_of_match`. It integrates with the common ADAU1372 DAI/control implementation and supplies the only bus-specific mode-switch hook.

## Risks
The SPI-mode sequence is timing/protocol sensitive; removing or reordering the dummy reads can make subsequent regmap accesses fail. The wrapper changes only `read_flag_mask`; any additional SPI protocol changes must stay synchronized with the hardware data sheet and common regmap assumptions. Probe does not check return values from dummy reads because they run later in `switch_mode`.

## Test/build signals
Build with SPI regmap and ADAU1372 core. Runtime tests should confirm SPI probe, successful mode switch after power-up, readable/writable registers via regmap, and normal playback/capture through the shared DAI. Logic-analyzer validation can confirm the three CLATCH-low dummy transactions.
