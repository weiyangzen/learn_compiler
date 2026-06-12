# Research: sources/linux/sound/soc/sdw_utils/Makefile

## Purpose
This Makefile defines the object list for the SoundWire ASoC utility module.

## Important APIs/Data Structures
`snd-soc-sdw-utils-y` includes common utilities and codec helpers: DMIC, Realtek codecs and amps, CS35L56 bridge, CS42L42, CS42L43, CS42L45, CS47L47, Cirrus amp, Maxim, and TI amp helpers. `obj-$(CONFIG_SND_SOC_SDW_UTILS)` emits `snd-soc-sdw-utils.o`.

## Control Flow
There is no runtime flow. The build system combines all listed helper objects into one module/object when the Kconfig symbol is enabled.

## Dependencies
The object list assumes all helper sources can include ASoC, SoundWire, ACPI, and codec-specific headers needed by their code paths.

## Integration Points
Machine drivers and generic SoundWire card code link to exported namespace `SND_SOC_SDW_UTILS` helpers compiled here.

## Risks
Adding a helper to this aggregate can introduce new unconditional compile dependencies for the whole utility module. Optional codec helpers are not individually gated in this file.

## Test/Build Signals
Build with `CONFIG_SND_SOC_SDW_UTILS=m` should compile and link every listed helper into `snd-soc-sdw-utils.o` and provide exported utility symbols.
