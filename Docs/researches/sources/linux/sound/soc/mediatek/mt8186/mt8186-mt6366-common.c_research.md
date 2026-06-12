# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-mt6366-common.c

## Purpose
This file provides common helper routines shared by MT8186 machine drivers using the MT6366/MT6358 codec path. It initializes the codec/AFe MTKAIF protocol and patches backend DAI link codec definitions from device tree nodes.

## Important APIs/Data Structures
- `mt8186_mt6366_init()` finds the AFE and codec components from an ALSA runtime, sets the codec MTKAIF protocol to `MT6358_MTKAIF_PROTOCOL_1`, records the same protocol in `afe_priv->mtkaif_protocol`, and syncs DAPM.
- `mt8186_mt6366_card_set_be_link()` conditionally calls `snd_soc_of_get_dai_link_codecs()` for a named backend link and device-tree node.
- Both helpers are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow
During primary codec runtime initialization, the machine driver calls `mt8186_mt6366_init()`. The helper looks up components, programs codec protocol state, stores AFE private protocol state, then runs `snd_soc_dapm_sync()` and returns any error. During legacy card probing, the machine driver iterates DAI links and calls `mt8186_mt6366_card_set_be_link()` to replace placeholder codec components on matching links.

## Dependencies
The file depends on ALSA SoC APIs, codec header `mt6358.h`, common platform card support, `mt8186-afe-common.h`, and its own public header.

## Integration Points
`mt8186-mt6366.c` uses both helpers. The common init function is wrapped by `primary_codec_init()`, while backend link patching is used for legacy device-tree child nodes named `playback-codecs` and `headset-codec`.

## Risks
The init path assumes `snd_soc_rtdcom_lookup(rtd, AFE_PCM_NAME)` and the first codec component are valid. Link patching is string-name based and only acts when `strcmp(link->name, link_name) == 0`, so machine link name drift breaks legacy codec binding.

## Test/Build Signals
Build signals are successful symbol export and header prototype matching. Runtime signals include MTKAIF protocol 1 being applied, no DAPM sync errors, and backend links resolving codecs from device tree when legacy nodes are present.
