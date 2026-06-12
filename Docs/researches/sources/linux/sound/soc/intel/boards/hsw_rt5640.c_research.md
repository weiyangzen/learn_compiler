# Research: sources/linux/sound/soc/intel/boards/hsw_rt5640.c

## Purpose
This file is the Haswell Lynx Point machine driver for a Realtek RT5640 codec. It defines FE DPCM links for system/offload/loopback paths and one SSP0 codec BE link.

## Important APIs and Data Structures
Static DAPM widgets/routes model headphones, mic, and BE connections. `card_dai_links` contains four frontend links and one SSP0 backend link. `codec_link_hw_params_fixup()` constrains backend parameters to 48 kHz, stereo, 16-bit, and `codec_link_hw_params()` sets RT5640 sysclk and a codec register filter bit.

## Control Flow
Probe sets the card device, reads `snd_soc_acpi_mach` platform data, fixes platform names, and registers the card. During BE negotiation, fixup forces DSP-facing constraints before `codec_link_hw_params()` configures the RT5640.

## Dependencies
The driver depends on ASoC DPCM, RT5640 codec definitions, and ACPI machine platform data. It uses the Haswell platform component name `haswell-pcm-audio`.

## Integration Points
It integrates FE CPU DAIs named `System Pin`, `Offload0 Pin`, `Offload1 Pin`, and `Loopback Pin` with the backend `ssp0-port` and RT5640 `rt5640-aif1`. The ASoC core routes dynamic frontends through the codec backend.

## Risks
The forced 48 kHz/stereo/16-bit backend must match firmware DSP conversion assumptions. The direct codec register update by numeric address is brittle if codec register definitions change. Static platform and DAI names must match the Haswell driver.

## Test and Build Signals
Build requires RT5640 and Haswell ASoC support. Runtime signals include successful card registration, playback on system/offload FEs, capture on system/loopback, and correct SSP0 backend parameter fixups in ASoC debug traces.
