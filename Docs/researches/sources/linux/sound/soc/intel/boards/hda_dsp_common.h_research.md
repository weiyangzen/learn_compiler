# Research: sources/linux/sound/soc/intel/boards/hda_dsp_common.h

## Purpose
This header declares the shared HDMI-control helper used by Intel HDA-DSP machine drivers. It also provides a disabled-configuration stub so callers can compile without SOF HDA audio codec support.

## Important APIs and Data Structures
The primary API is `hda_dsp_hdmi_build_controls(struct snd_soc_card *card, struct snd_soc_component *comp)`. Included headers expose `hda_codec`, HDA display power helpers, and hdac_hda private data.

## Control Flow
There is no runtime flow in the header beyond conditional compilation. If `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC` is enabled, callers link to the real implementation; otherwise the inline stub returns `-EINVAL`.

## Dependencies
The header depends on HDA codec and hdac_hda declarations. It is consumed by board drivers that perform late HDMI control registration.

## Integration Points
Board files include this header and call the helper from card late-probe callbacks after saving the HDMI codec component during DAI link initialization.

## Risks
Callers must handle `-EINVAL` when the helper is stubbed or when no HDMI component is available. The header exposes HDA implementation types to users, so include-order and Kconfig dependencies need to remain consistent.

## Test and Build Signals
Builds should pass with both enabled and disabled `CONFIG_SND_SOC_SOF_HDA_AUDIO_CODEC`. Runtime HDMI controls are only expected in the enabled case.
