# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_dmic.c

## Purpose
This file provides the generic SoundWire DMIC DAPM setup helper. It is a small shared callback for adding a SoC-level digital microphone widget and route to an ASoC card.

## Important APIs/Data Structures
- `dmic_widgets[]` defines `SND_SOC_DAPM_MIC("SoC DMIC", NULL)`.
- `dmic_map[]` routes `SoC DMIC` into `DMic`.
- `asoc_sdw_dmic_init()` installs the widget and route into the card DAPM context and is exported in the `SND_SOC_SDW_UTILS` namespace.

## Control Flow
The init function obtains the card and DAPM context from the runtime. It first adds the DMIC widget with `snd_soc_dapm_new_controls()`. If that fails, it logs and returns without adding routes. If widgets are added, it adds `dmic_map` and logs route failures before returning the route status.

## Dependencies
Depends on ASoC core, ACPI declarations, DAPM, and SoundWire utility declarations. It is a generic helper and does not inspect a codec-specific DAI.

## Integration Points
This callback integrates with SoundWire machine construction where a generic DMIC endpoint needs common card-level DAPM. It uses the same DAPM infrastructure that `soc_sdw_utils.c` uses for codec-specific widgets and routes.

## Risks
The route endpoint names are hard-coded; `DMic` must exist in the codec or link topology. The function is not idempotent by itself, so repeated calls could attempt duplicate widget/route creation unless the caller gates it.

## Test/Build Signals
Build signal is resolution of `asoc_sdw_dmic_init`. Runtime signals are absence of `DMic widget addition failed` and `DMic map addition failed` errors, plus visible `SoC DMIC`/`DMic` DAPM graph connectivity.
