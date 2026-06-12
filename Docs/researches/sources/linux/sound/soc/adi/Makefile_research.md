# Research: sources/linux/sound/soc/adi/Makefile

## Purpose
This Makefile maps ADI ASoC Kconfig symbols to module objects for the AXI I2S and AXI SPDIF drivers.

## Important APIs and Data Structures
- `snd-soc-adi-axi-i2s-y := axi-i2s.o` defines the I2S composite module.
- `snd-soc-adi-axi-spdif-y := axi-spdif.o` defines the SPDIF composite module.
- `obj-$(CONFIG_SND_SOC_ADI_AXI_I2S)` and `obj-$(CONFIG_SND_SOC_ADI_AXI_SPDIF)` control inclusion.

## Control Flow
Kbuild includes the composite module object matching each enabled tristate. Module names are stable even though each currently contains one source object.

## Dependencies
The rules depend on symbols from `sources/linux/sound/soc/adi/Kconfig` and on the two C source files in the same directory.

## Integration Points
This Makefile is reached through the top-level ASoC Makefile when `CONFIG_SND_SOC` descends into `adi/`.

## Risks
Symbol or object-name mismatches would make selected ADI drivers disappear from builds. Composite module naming should stay aligned with expected module names in packaging or modprobe rules.

## Test and Build Signals
Targeted builds with `CONFIG_SND_SOC_ADI_AXI_I2S=m` or `CONFIG_SND_SOC_ADI_AXI_SPDIF=m` should produce the corresponding `snd-soc-adi-axi-*` modules.
