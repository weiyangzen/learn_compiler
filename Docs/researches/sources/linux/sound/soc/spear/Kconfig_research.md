# Research: sources/linux/sound/soc/spear/Kconfig

## Purpose
This Kconfig fragment defines ST SPEAr ASoC support symbols.

## Important APIs/Data Structures
The menu contains `SND_SPEAR_SOC`, `SND_SPEAR_SPDIF_OUT`, and `SND_SPEAR_SPDIF_IN`. `SND_SPEAR_SOC` is tristate and selects generic DMAengine PCM; the SPDIF symbols are tristate feature symbols.

## Control Flow
No runtime flow is present. Kconfig choices control whether PCM support and SPDIF input/output objects are compiled.

## Dependencies
The fragment has no explicit architecture dependency here, so parent menus or platform code must control visibility and selection.

## Integration Points
The symbols map to objects in the local Makefile: PCM DMA platform support plus SPDIF input and output drivers.

## Risks
The SPDIF symbols do not explicitly depend on `SND_SPEAR_SOC`, even though both SPDIF drivers call `devm_spear_pcm_platform_register`. Link correctness depends on platform Kconfig selecting compatible combinations.

## Test/Build Signals
Compile tests should enable input, output, and PCM support together and check module link dependencies.
