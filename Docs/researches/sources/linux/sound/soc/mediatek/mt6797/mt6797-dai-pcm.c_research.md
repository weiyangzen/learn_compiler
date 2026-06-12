# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-dai-pcm.c

## Purpose
This file registers and configures two MT6797 modem PCM interface DAIs. It provides DAPM mixers/routes between DL/ADDA sources and modem PCM playback/capture endpoints and programs PCM interface registers during hw_params.

## Important APIs/Data Structures
- Local enums define PCM field values for clock polarity, modem selection, sync type, BT mode, AFIFO source, master/slave mode, word length, rate mode, format, and enable.
- Mixer arrays route ADDA UL or DL channels into PCM playback channels.
- `mtk_dai_pcm_widgets[]` defines PCM playback mixers, DAPM supplies for PCM1/PCM2 enable bits, modem inputs/outputs, and route endpoints.
- `mtk_dai_pcm_routes[]` connects PCM playback/capture streams to supplies, modem pins, and source mixers.
- `mtk_dai_pcm_hw_params()` calculates a rate register code and writes `PCM_INTF_CON1` or `PCM2_INTF_CON`.
- `mtk_dai_pcm_driver[]` registers `PCM 1` and `PCM 2` bidirectional DAIs.
- `mt6797_dai_pcm_register()` appends DAI drivers, widgets, and routes to the AFE sub-DAI list.

## Control Flow
At probe, registration adds PCM DAI resources to `afe->sub_dais`. At hw_params, the function checks playback and capture widget active state and returns early if either side is already active, preserving existing symmetric settings. Otherwise it builds a register value for the target DAI ID and updates the corresponding PCM interface register except the enable bit.

## Dependencies
The file depends on MT6797 rate transforms, interconnection IDs, register field macros, regmap, and ALSA DAPM widget activity tracking. Route names are shared with ADDA and hostless modules.

## Integration Points
The MT6797 machine driver exposes `PCM 1` and `PCM 2` as no-PCM backend links. Hostless speech routes also use PCM capture/playback channel widgets, making this module part of modem and internal speech routing.

## Risks
- `mtk_dai_pcm_hw_params()` dereferences playback and capture widgets from `snd_soc_dai_get_widget_*()` without NULL checks.
- The early return when either direction is active can skip reconfiguration for a second stream that requests incompatible parameters; symmetric rate/sample bits on the DAI reduces but does not eliminate this risk.
- Register masks use `0xfffffffe`, so reserved bits may be overwritten if hardware definitions change.

## Test/Build Signals
Build with MT6797 platform ensures register field macros resolve. Runtime tests should exercise PCM1/PCM2 playback/capture at 8/16/32/48 kHz, simultaneous bidirectional streams, modem pin DAPM routes, and hostless speech routes.
