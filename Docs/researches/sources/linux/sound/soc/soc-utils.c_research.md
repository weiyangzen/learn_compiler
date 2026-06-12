# Research: sources/linux/sound/soc/soc-utils.c

## Purpose
Provides small ASoC utility helpers for error logging, frame/BCLK calculations, and the global dummy codec/platform/DAI used when a real component is absent.

## Important APIs/Data Structures
Exports `snd_soc_ret()`, `snd_soc_calc_frame_size()`, `snd_soc_params_to_frame_size()`, `snd_soc_calc_bclk()`, `snd_soc_params_to_bclk()`, and `snd_soc_tdm_params_to_bclk()`. Dummy support is built around `dummy_dma_hardware`, `dummy_platform`, `dummy_codec`, `dummy_dai`, and exported `snd_soc_dummy_dlc`.

## Control Flow
Clock helpers derive sample width from PCM params when needed, multiply by channel or slot counts, and optionally round slots to a multiple. `snd_soc_util_init()` creates a faux device whose probe registers dummy codec and platform components; `snd_soc_util_exit()` destroys it.

## Dependencies
Uses ALSA PCM params, ASoC component/DAI registration, Linux faux devices, export symbols, and `roundup()`.

## Integration Points
Dummy checks are consumed by ASoC card/link setup through `snd_soc_dai_is_dummy()`, `snd_soc_component_is_dummy()`, and `snd_soc_dlc_is_dummy()`.

## Risks
Clock calculations use `int` arithmetic, so extreme rates/slots can overflow. Dummy hardware exposes broad capabilities and must not mask real hardware constraints.

## Test/Build Signals
The paired KUnit file validates BCLK helper behavior. The exported symbols are GPL-only except the internal dummy component probe path.
