# Research: sources/linux/sound/soc/codecs/adau1761-spi.c

## Purpose
This file is the SPI transport wrapper for ADAU1361, ADAU1461, ADAU1761, and ADAU1961 codec variants. It configures SPI regmap framing, performs the required SPI-mode switch sequence, delegates probe to the shared ADAU1761/17x1 core, and delegates remove to shared cleanup.

## Important APIs/data structures
`adau1761_spi_switch_mode()` performs three dummy `spi_w8r8()` transfers to put the codec in SPI mode. `adau1761_spi_probe()` validates the SPI ID, copies `adau1761_regmap_config`, sets `val_bits = 8`, `reg_bits = 24`, and `read_flag_mask = 0x1`, then calls `adau1761_probe()` with variant data and the switch-mode callback. `adau1761_spi_remove()` calls `adau17x1_remove()`.

## Control flow
The module registers SPI driver `adau1761`. Probe selects the variant from `spi_device_id`, creates a managed SPI regmap, and hands off to the common core. The common core can invoke the switch-mode callback during its power/register-access sequence. Remove invokes common cleanup.

## Dependencies
Dependencies are SPI, regmap SPI support, module/device tables, ASoC, and declarations from `adau1761.h`. The shared ADAU1761 implementation is required but not part of the listed sources.

## Integration points
The wrapper binds SPI IDs and OF compatibles for `adi,adau1361`, `adi,adau1461`, `adi,adau1761`, and `adi,adau1961`. It provides the bus-specific SPI mode-switch hook and 24-bit SPI register framing expected by the common core.

## Risks
SPI mode switching is protocol sensitive; without the three dummy reads the device may not accept SPI register accesses. The wrapper returns `-EINVAL` if no SPI ID is available, so firmware-only matches must still resolve to an ID path in this source context. Incorrect variant IDs or regmap widths will make the shared core configure the wrong device or fail I/O.

## Test/build signals
Build with the shared ADAU1761 core and SPI regmap support. Runtime tests should probe all SPI IDs/OF compatibles, confirm the dummy-read mode switch occurs before real register traffic, verify shared component registration, exercise remove cleanup, and perform basic audio/control operations through the common core.
