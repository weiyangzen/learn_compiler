# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_cs42l45.c

## Purpose
This file provides Cirrus CS42L45 SoundWire runtime helpers for the generic ASoC SoundWire machine support. It covers headset jack setup and a DMIC component-string marker used by card/user-space configuration.

## Important APIs/Data Structures
- `soc_jack_pins[]` maps CS42L45 headphone/headset output pins and microphone/headset input pins to `SND_JACK_HEADPHONE` and `SND_JACK_MICROPHONE`.
- `asoc_sdw_cs42l45_hs_rtd_init()` is the headset runtime init exported in the `SND_SOC_SDW_UTILS` namespace.
- `asoc_sdw_cs42l45_dmic_rtd_init()` is the microphone runtime init exported in the same namespace.
- Uses `struct asoc_sdw_mc_private` card drvdata for the shared `sdw_headset` jack.

## Control Flow
`asoc_sdw_cs42l45_hs_rtd_init()` appends `hs:cs42l45` to `card->components`, creates a card jack named `Jack` with mechanical, headset, and line-out capabilities, then registers that jack with the codec component via `snd_soc_component_set_jack()`. Any allocation, jack creation, or codec registration failure is returned immediately.

`asoc_sdw_cs42l45_dmic_rtd_init()` only appends `mic:cs42l45-dmic` to `card->components` and returns allocation status.

## Dependencies
The file depends on ASoC card/component/DAI helpers, jack definitions, and `sound/soc_sdw_utils.h`. It is wired from `soc_sdw_utils.c` codec entries for CS42L45/CS42L49 style SDCA endpoints.

## Integration Points
The headset helper is invoked by the generic `asoc_sdw_rtd_init()` path through codec DAI metadata. It integrates with `soc-card.c` jack creation and `soc-component.c` jack registration. The DMIC helper contributes to the final card component string consumed by user-space profiles.

## Risks
Pin names are literal ABI-facing DAPM names; a mismatch with codec widgets breaks jack pin reporting. The helper assumes codec index 0 in the runtime is the CS42L45 component. Repeated `card->components` appends depend on init being called once per DAI by `soc_sdw_utils.c`.

## Test/Build Signals
Build coverage requires `SND_SOC_SDW_UTILS` users to resolve the exported symbols. Runtime signals are successful jack creation, no `Failed to create jack` or `Failed to register jack` errors, and a `card->components` string containing `hs:cs42l45` or `mic:cs42l45-dmic`.
