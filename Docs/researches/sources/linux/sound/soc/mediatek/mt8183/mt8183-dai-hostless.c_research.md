# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-dai-hostless.c

## Purpose
This file implements two hostless MT8183 DAIs: one for ADDA loopback and one for speech routing. Hostless DAIs route audio internally through the AFE without normal host memory-interface playback/capture endpoints.

## Important APIs and data structures
`mtk_dai_hostless_routes` describes loopback and speech DAPM routes between ADDA, PCM captures/playbacks, and hostless streams. `mtk_dai_hostless_startup()` applies the base AFE PCM hardware constraints to the substream. `mtk_dai_hostless_driver` exposes `Hostless LPBK DAI` and `Hostless Speech DAI`, each with playback and capture stream definitions. `mt8183_dai_hostless_register()` registers the drivers and routes as a sub-DAI block.

## Control flow
The AFE core calls `mt8183_dai_hostless_register()` during probe. Registration allocates a sub-DAI, adds it to the list, and assigns DAI drivers plus DAPM routes. At PCM open, startup copies `afe->mtk_afe_hardware` to the substream runtime through `snd_soc_set_runtime_hwparams()`. DAPM routes determine which ADDA/PCM internal paths are powered for hostless loopback or speech.

## Dependencies
The file depends on `mt8183-afe-common.h` for DAI IDs and `mtk_base_afe` access. It relies on the ADDA and PCM DAI files defining DAPM endpoints named in its routes.

## Integration points
The hostless DAIs are included in the combined AFE DAI component from `mt8183-afe-pcm.c`. Their routes connect to `ADDA_DL_CH*`, `ADDA Capture`, `PCM 1 Capture`, `PCM 2 Capture`, and PCM playback channel widgets supplied by the ADDA and PCM DAI implementations.

## Risks
Route names are string-coupled to other DAI files, so renaming ADDA or PCM widgets breaks hostless paths without compiler errors. The startup path assumes `afe->mtk_afe_hardware` is initialized before any hostless stream opens.

## Test and build signals
Build signals are simple: this object must link into `snd-soc-mt8183-afe`. Runtime signals are visible hostless DAI stream names, successful open with expected hardware constraints, and DAPM graph activation through ADDA/PCM endpoints for loopback and speech scenarios.
