# Research: sources/linux/sound/soc/intel/boards/ehl_rt5660.c

## Purpose
This file implements the Elkhart Lake ASoC machine driver for RT5660 codec boards with DMIC and iDisp HDMI backends. It binds a fixed set of backend DAI links and uses dummy HDMI codecs when the iDisp codec is unavailable.

## Important APIs and Data Structures
`struct sof_card_private` tracks the HDMI PCM list and whether a real iDisp codec exists. `struct sof_hdmi_pcm` maps HDMI DAI links to codec DAIs. Static `snd_soc_dai_link` entries cover SSP0 codec, DMIC01, DMIC16k, and four iDisp links. `rt5660_hw_params()` configures RT5660 PLL and sysclk from BCLK-derived rates.

## Control Flow
Probe allocates context, initializes the HDMI list, fixes platform names from `snd_soc_acpi_mach`, calls `hdmi_link_init()` to retain real HDMI codecs or replace them with dummy codecs, and registers the card. Each HDMI backend runs `hdmi_init()` to save the codec component. Late probe calls `hda_dsp_hdmi_build_controls()` when a real iDisp codec was detected.

## Dependencies
The driver depends on ASoC, RT5660 codec definitions, ACPI machine parameters, and `hda_dsp_common` for HDMI control construction. It assumes topology BE IDs matching the static links and platform name replacement through `snd_soc_fixup_dai_links_platform_name()`.

## Integration Points
It integrates with the SOF/HDA display-audio codec through the iDisp DAI links and with topology PCM naming through fixed link IDs. The card exposes DAPM controls for speaker, two headset mic biases, DMIC, and line out.

## Risks
The HDMI link range constants must match the static DAI link array; an off-by-one change can rewrite the wrong codec component. Late probe returns `-ENOENT` if no HDMI PCM was initialized, so topology/card registration ordering matters. RT5660 PLL input uses `params_rate() * 50`, which must match the actual BCLK format.

## Test and Build Signals
Build requires RT5660 codec and HDA DSP HDMI helper support. Runtime validation should confirm SSP0 playback/capture, both DMIC links, HDMI playback controls when `IDISP_CODEC_MASK` is present, and dummy-codec registration when HDMI codec support is absent.
