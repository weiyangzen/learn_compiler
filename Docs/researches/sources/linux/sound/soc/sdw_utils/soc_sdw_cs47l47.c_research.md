# Research: sources/linux/sound/soc/sdw_utils/soc_sdw_cs47l47.c

## Purpose
This file mirrors the CS42L45 helper shape for Cirrus CS47L47 SoundWire devices. It supplies generic machine-driver callbacks for headset jack setup and DMIC card-component annotation.

## Important APIs/Data Structures
- `soc_jack_pins[]` lists CS47L47 output/input pin names and their jack masks.
- `asoc_sdw_cs47l47_hs_rtd_init()` creates and binds the headset jack.
- `asoc_sdw_cs47l47_dmic_rtd_init()` appends the DMIC component marker.
- The functions use `struct snd_soc_pcm_runtime`, `struct snd_soc_dai`, `struct snd_soc_card`, and `struct asoc_sdw_mc_private`.

## Control Flow
The headset init fetches the card, first codec component, and shared SoundWire headset jack from card private data. It appends `hs:cs47l47`, creates a `Jack` with mechanical/headset/lineout capability and four codec-specific pins, then calls `snd_soc_component_set_jack()`.

The DMIC init appends `mic:cs47l47-dmic` and exits. Both paths convert failed devm string allocation to `-ENOMEM`.

## Dependencies
The file depends on ASoC jack, card, component, DAI, and SoundWire utility declarations. Its exported symbols are referenced from the CS47L47 entry in `soc_sdw_utils.c`.

## Integration Points
Runtime init is reached through the generic SoundWire codec table, while jack creation ultimately uses `soc-card.c` and codec jack registration uses `soc-component.c`. The generated `card->components` text is part of machine identity for user-space policy.

## Risks
The four hard-coded pin names must match codec DAPM names exactly. The helper uses `snd_soc_rtd_to_codec(rtd, 0)`, so malformed DAI links with another codec first would bind the jack incorrectly. No explicit guard prevents double jack creation if the higher-level `rtd_init_done` state is mishandled.

## Test/Build Signals
Expected build signal is successful namespace export resolution. Runtime validation includes jack creation without logged errors and card component strings containing `hs:cs47l47` or `mic:cs47l47-dmic`.
