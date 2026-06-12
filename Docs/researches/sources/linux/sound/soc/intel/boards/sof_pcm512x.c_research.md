# Research: sources/linux/sound/soc/intel/boards/sof_pcm512x.c

## Purpose
This SOF machine driver supports TI PCM512x codec boards such as UP/UP2 with Hifiberry DAC+ HAT. It manually creates SSP codec, optional DMIC, and optional HDMI playback links.

## Important APIs and Data Structures
Driver quirks encode SSP codec port, SSP capture enablement, and DMIC enablement. `struct sof_card_private` stores HDMI PCM list and iDisp presence. `sof_pcm512x_codec_init()`, `aif1_startup()`, and `aif1_shutdown()` manipulate PCM512x GPIO registers. `sof_card_dai_links_create()` builds local DAI links.

## Control Flow
Probe chooses legacy BYT/CHT or newer behavior, applies DMI quirks, derives SSP/DMIC/HDMI counts, allocates DAI links, initializes the HDMI list, fixes platform names, stores context, and registers the card. Late probe skips legacy CPUs, checks collected HDMI PCMs, and builds HDA HDMI controls when iDisp is present.

## Dependencies
The driver depends on ASoC, PCM512x codec register definitions, Intel SoC quirk helpers, ACPI machine data, DMI, and `hda_dsp_common` for HDMI controls.

## Integration Points
It integrates with topology DAI names `SSP%d Pin` on newer platforms and `ssp%d-port` on legacy BYT/CHT. It uses `IDISP_CODEC_MASK` to choose real or dummy HDMI codecs and fixes platform component names from `mach_params.platform`.

## Risks
Global `is_legacy_cpu` and static card/link state are not multi-instance safe. PCM512x GPIO programming is hard-coded for the HAT use case. Late probe returns `-EINVAL` if HDMI links were expected but not initialized. DMI quirk overrides affect topology compatibility.

## Test and Build Signals
Build requires PCM512x and HDA DSP common support. Runtime signals include correct SSP port selection, PCM512x GPIO enable/disable on stream startup/shutdown, optional DMIC links, HDMI control creation on non-legacy iDisp systems, and successful registration on BYT/CHT without HDMI.
