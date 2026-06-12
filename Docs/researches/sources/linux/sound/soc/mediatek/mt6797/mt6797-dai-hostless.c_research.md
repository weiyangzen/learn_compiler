# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-dai-hostless.c

## Purpose
This file registers MT6797 hostless DAIs for internal loopback and speech paths. Hostless DAIs expose playback/capture endpoints that route through existing ADDA and PCM widgets without normal host memory-interface data movement.

## Important APIs/Data Structures
- `mtk_dai_hostless_routes[]` connects hostless loopback DL to ADDA DL mixers and hostless loopback UL to ADDA capture.
- The same route table connects hostless speech DL/UL through ADDA and PCM capture/playback channel widgets.
- `mtk_dai_hostless_startup()` applies the platform PCM hardware constraints to the substream.
- `mtk_dai_hostless_driver[]` registers `Hostless LPBK DAI` and `Hostless Speech DAI`, both bidirectional.
- `mt6797_dai_hostless_register()` appends hostless DAI drivers and routes to the platform sub-DAI list.

## Control Flow
Probe-time registration adds the hostless DAI definitions into `afe->sub_dais`. At stream startup, the DAI sets runtime hwparams from `afe->mtk_afe_hardware`. DAPM route activation, rather than custom trigger code, establishes loopback or speech interconnect paths.

## Dependencies
The file depends on route/widget names provided by ADDA and PCM DAI modules and on `afe->mtk_afe_hardware` being initialized before startup. It uses ALSA SoC DAI and DAPM APIs through `mt6797-afe-common.h`.

## Integration Points
The MT6797 machine driver exposes these hostless DAIs as dynamic FE links with `ignore_suspend`. They interoperate with ADDA and PCM backend routes registered by sibling files.

## Risks
- Route names are string-coupled to other DAI modules; renaming widgets in ADDA or PCM breaks hostless paths without compiler errors.
- Startup only sets hwparams and has no hw_params/trigger validation, so route correctness depends entirely on DAPM and common ASoC behavior.
- Hostless streams ignore suspend at the machine-card level, so power-management interactions need hardware validation.

## Test/Build Signals
Build validates DAI registration linkage. Runtime signals are visible hostless PCM devices, successful loopback/speech route activation in DAPM debugfs, and stable suspend/resume while hostless streams are active.
