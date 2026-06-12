# Research: sources/linux/sound/soc/codecs/adau1977-spi.c

## Purpose
Provides the SPI transport driver for ADAU1977/ADAU1978/ADAU1979 ADC devices, including SPI control-mode entry.

## Important APIs/Data Structures
`adau1977_spi_switch_mode()` performs three dummy `spi_w8r8()` reads to switch CLATCH/SPI mode. `adau1977_spi_probe()` copies the shared regmap config, sets 8-bit values, 16-bit register framing, read flag `0x1`, and calls `adau1977_probe()`. SPI and OF tables advertise the three family members.

## Control Flow
Probe validates a SPI ID, initializes the regmap, and delegates all codec initialization to the shared driver with the mode-switch callback. The module uses `module_spi_driver()` for registration.

## Dependencies
Depends on Linux SPI, OF, module/device-table, regmap, ASoC, and local `adau1977.h`.

## Integration Points
Connects SPI modalias and device-tree compatibles to the ADAU1977 core and supplies bus-specific register protocol details.

## Risks
The SPI ID table maps `"adau1979"` to `ADAU1978`, mirroring the I2C file. Probe returns `-EINVAL` when no SPI ID is present. The dummy-read mode-switch sequence assumes the device tolerates the reads before normal regmap access.

## Test/Build Signals
Build should link the shared probe/config and produce SPI/OF module tables. Runtime probe should show successful SPI regmap initialization, mode switch, regulator/reset sequencing, and ASoC component registration.
