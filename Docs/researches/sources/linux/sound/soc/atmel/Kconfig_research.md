# Research: sources/linux/sound/soc/atmel/Kconfig

## Purpose
This Kconfig fragment defines the Atmel/Microchip ASoC platform, machine, and peripheral driver options. It covers legacy SSC PDC/DMA paths, board-level codec integrations, CLASSD, PDMIC, I2S, and newer Microchip I2S/SPDIF/PDMC drivers.

## Important APIs and Data Structures
Important symbols include internal helpers `SND_ATMEL_SOC_PDC`, `SND_ATMEL_SOC_DMA`, `SND_ATMEL_SOC_SSC`, selectable SSC variants `SND_ATMEL_SOC_SSC_PDC` and `SND_ATMEL_SOC_SSC_DMA`, machine drivers such as `SND_ATMEL_SOC_WM8904`, and peripheral drivers such as `SND_ATMEL_SOC_CLASSD`, `SND_ATMEL_SOC_PDMIC`, and `SND_ATMEL_SOC_I2S`.

## Control Flow
There is no executable flow. Configuration flow uses dependencies and `select` statements to ensure required PCM backends, codec drivers, `REGMAP_MMIO`, and DMAEngine helpers are enabled with each driver.

## Dependencies
The menu depends on `HAS_IOMEM`. Individual drivers depend on `ARCH_AT91`, `COMPILE_TEST`, `OF`, `ATMEL_SSC`, `I2C`, `COMMON_CLK`, and ASoC codec/helper symbols as appropriate.

## Integration Points
The symbols feed `sound/soc/atmel/Makefile`, deciding which platform objects and machine drivers are built. Board device trees and machine drivers then bind these modules to actual audio hardware.

## Risks
Several options use `select`, so invalid lower-level combinations can be forced if dependencies are incomplete. Legacy SSC support selects both PDC and DMA helper infrastructure via `SND_ATMEL_SOC_SSC`, matching Makefile comments about built-in constraints.

## Test and Build Signals
Build signals are allyesconfig/allmodconfig coverage and targeted builds for SSC PDC, SSC DMA, WM8904, CLASSD, PDMIC, and I2S. Runtime signals are successful probe for matching OF/board devices and correct codec/helper module availability.
