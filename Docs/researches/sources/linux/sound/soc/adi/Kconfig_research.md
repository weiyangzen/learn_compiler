# Research: sources/linux/sound/soc/adi/Kconfig

## Purpose
This Kconfig file defines Analog Devices ASoC softcore driver options for AXI I2S and AXI SPDIF peripherals.

## Important APIs and Data Structures
- `SND_SOC_ADI_AXI_I2S` enables the ADI AXI-I2S ASoC driver.
- `SND_SOC_ADI_AXI_SPDIF` enables the ADI AXI-SPDIF transmitter driver.
- Both options select `SND_SOC_GENERIC_DMAENGINE_PCM` and `REGMAP_MMIO`.

## Control Flow
The options are displayed in the `Analog Devices` menu sourced by the ASoC root Kconfig. When selected, Kconfig ensures the generic DMAengine PCM helper and MMIO regmap support are available.

## Dependencies
The file relies on the parent ASoC menu for `SND_SOC` context and on generic DMAengine/regmap infrastructure. It does not add explicit device-tree or architecture dependencies.

## Integration Points
Selections feed `sources/linux/sound/soc/adi/Makefile`, building `axi-i2s.c` and `axi-spdif.c` into their module objects.

## Risks
Without explicit platform dependencies these drivers can be built broadly; this is usually desirable for softcores but means compile coverage must catch portability issues. Missing `select` entries would break the drivers' use of DMAengine PCM or MMIO regmap APIs.

## Test and Build Signals
Kconfig parsing, visibility under ASoC, and successful builds of `snd-soc-adi-axi-i2s` and `snd-soc-adi-axi-spdif` validate this file.
