# Research: sources/linux/sound/soc/mediatek/common/mtk-soundcard-driver.h

## Purpose
This header defines shared data contracts for MediaTek ASoC machine and sound-card drivers. It provides common PCM constraint metadata, platform card state, optional SOF private data, and shared probe/startup entry points used by card drivers that want common playback and capture startup behavior.

## Important APIs/Data Structures
- `enum mtk_pcm_constraint_type` names playback, capture, HDMI/DP, and max constraint classes.
- `struct mtk_pcm_constraints_data` carries optional ALSA channel and rate constraint lists.
- `struct mtk_platform_card_data` binds an `snd_soc_card`, jack list, PCM constraints, counts, and platform flags.
- `struct mtk_soundcard_pdata` describes card name, card data, optional SOF private data, and a SoC-specific `soc_probe` hook.
- Exported symbols include common playback/capture `snd_soc_ops`, `mtk_soundcard_startup()`, `parse_dai_link_info()`, `clean_card_reference()`, and `mtk_soundcard_common_probe()`.

## Control Flow
The header does not implement runtime flow. It sets up a pattern where a platform driver calls `mtk_soundcard_common_probe()`, common code can parse DAI links, an SoC callback can finish card-specific setup, and FE startup ops can call `mtk_soundcard_startup()` with the desired constraint class.

## Dependencies
It forward-declares `mtk_sof_priv`, `mtk_soc_card_data`, and `snd_pcm_hw_constraint_list`, and relies on ALSA SoC types such as `snd_soc_card`, `snd_soc_jack`, `snd_soc_ops`, `snd_pcm_substream`, and `platform_device` being available through including translation units.

## Integration Points
This file is a common machine-driver interface for MediaTek sound cards. It integrates with ALSA SoC cards, jack reporting, PCM hardware constraints, optional SOF metadata, DAI-link parsing, cleanup helpers, and SoC-specific probe callbacks.

## Risks
The structure layout is a shared ABI within the driver tree, so field changes can break multiple machine drivers. Constraint arrays require matching `num_pcm_constraints`; bad counts or null lists would surface as startup-time ALSA configuration failures. The header also depends on include ordering for several non-forward-declared ALSA and platform types.

## Test/Build Signals
Build validation comes from any MediaTek sound-card driver that includes this header and links against the common soundcard implementation. Runtime signals are successful card registration, DAI-link parsing, jack setup, and PCM startup constraint application for playback, capture, and HDMI/DP paths.
