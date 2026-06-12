# Research: sources/linux/sound/soc/intel/boards/hda_dsp_common.c

## Purpose
This file provides shared HDMI control setup for Intel HDA-DSP based ASoC machine drivers. It maps topology HDMI FE PCMs to HDA codec converter PCMs, then asks the HDA codec layer to build user controls.

## Important APIs and Data Structures
`hda_dsp_hdmi_pcm_handle()` scans card runtimes for frontend PCMs with playback streams and IDs containing `HDMI`. `hda_dsp_hdmi_build_controls()` uses `hdac_hda_priv`, `hda_codec`, `hda_pcm`, `snd_hdac_display_power()`, and `snd_hda_codec_build_controls()`. The exported symbol is namespaced as `SND_SOC_INTEL_HDA_DSP_COMMON`.

## Control Flow
When enabled by `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC`, the build helper validates the component, retrieves the HDA codec private data, iterates the HDA codec PCM list, maps each converter index to the matching topology HDMI PCM, powers display audio on, builds codec controls, and powers display audio off.

## Dependencies
The code depends on HDA codec internals, display power helpers, ASoC card runtime iteration, and the hdac_hda codec bridge. Compilation of the main logic is conditional on SOF HDA audio codec support.

## Integration Points
Machine drivers call this from late probe after their HDMI backend `init` callback has captured the HDMI codec component. It is used by multiple board drivers that expose iDisp HDMI DAI links.

## Risks
The mapping relies on topology FE PCM IDs containing `HDMI` in the expected order. Missing or reordered PCM names leave `hda_pcm` entries unmapped and produce warnings. The helper assumes a valid `hdac_hda_priv` behind the component pointer.

## Test and Build Signals
Build signal is the namespaced exported symbol under `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC`. Runtime signals include HDMI mixer/control creation, debug logs mapping converters to PCM devices, and absence of `no PCM in topology` warnings.
