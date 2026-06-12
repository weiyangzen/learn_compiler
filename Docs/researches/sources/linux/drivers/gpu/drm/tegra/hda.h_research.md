# Research: sources/linux/drivers/gpu/drm/tegra/hda.h

## Purpose
`hda.h` declares the small HDA-to-HDMI audio format interface used by Tegra HDMI code.

## Important APIs/data structures
`struct tegra_hda_format` stores `sample_rate`, `channels`, `bits`, and `pcm`. The only function declaration is `tegra_hda_parse_format()`, which fills that structure from an HDA format word.

## Control flow
The header has no executable logic. It defines the data contract that lets HDMI code store the current audio stream format regardless of whether it came from HDA scratch registers or the HDMI codec hw_params path.

## Dependencies
It includes Linux types for `bool` and integer declarations. The implementation is in `hda.c`; the main consumer in this file set is `hdmi.c`.

## Integration points
`struct tegra_hdmi` embeds `struct tegra_hda_format format`. HDMI audio setup reads this structure to program audio N/CTS/AVAL, infoframes, and HDA presence behavior.

## Risks
The structure does not encode validity. Consumers infer validity from fields such as `sample_rate > 0`, so code that partially initializes it can cause bad HDMI audio programming. There is also no channel-layout metadata beyond count.

## Test/build signals
Build coverage comes from compiling `hda.c` and `hdmi.c`. Runtime signals are successful HDMI audio setup for HDA and SPDIF paths and sane values in debug logs emitted by HDMI audio configuration.
