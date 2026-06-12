# Research: sources/linux/sound/soc/meson/aiu-acodec-ctrl.c

## Purpose
This file implements the AIU internal analog-codec control component for Meson platforms with an integrated DAC path. It exposes DAI glue for I2S/PCM inputs and an ACODEC output, controls the source mux and lane selection, and registers an ASoC component on top of the AIU regmap.

## Important APIs and Data Structures
Important functions are `aiu_acodec_ctrl_register_component()`, `aiu_acodec_ctrl_mux_put_enum()`, `aiu_acodec_ctrl_input_hw_params()`, `aiu_acodec_of_xlate_dai_name()`, and `aiu_acodec_ctrl_component_probe()`. DAI ops reuse `meson_codec_glue_input_*` and `meson_codec_glue_output_startup()`.

`aiu_acodec_ctrl_dai_drv[]` defines `ACODEC CTRL ACODEC I2S IN`, `ACODEC CTRL ACODEC PCM IN`, and `ACODEC CTRL ACODEC OUT`. DAPM widgets include `ACODEC SRC` and `ACODEC OUT EN`; routes connect I2S/PCM inputs through the source mux to output capture.

## Control Flow
AIU probe calls `aiu_acodec_ctrl_register_component()` only on platforms whose AIU match data reports `has_acodec`. Component probe programs the DIN skew field to a documented working value. The source mux put callback disconnects the DAPM mux, writes both LRCLK and BCLK/MCLK source fields, then reconnects DAPM to the selected source. Input `hw_params` delegates to codec-glue format propagation, then clamps output channel bounds to the two-channel ACODEC limit.

## Dependencies
The file depends on ASoC DAPM/control/DAI APIs, bitfield helpers, AIU register definitions from `aiu.h`, AIU DT binding component ids, and `meson-codec-glue.h` for input/output glue behavior.

## Integration Points
It is registered from `aiu.c` as an additional component sharing the AIU device. Device-tree DAI references are translated through `aiu_of_xlate_dai_name()` with component id `AIU_ACODEC`. The component integrates with the Meson codec-glue path and downstream internal DAC codec.

## Risks
The mux update intentionally powers down the route before changing source fields; skipping this sequencing could glitch clocks/data. The fixed DIN skew is based on observed saturation behavior, so changes need audio validation. Only one selected lane is exposed to a two-channel output, and channel constraints are adjusted after glue setup. Source enum values must stay aligned with the hardware fields for disabled/I2S/PCM selection.

## Test and Build Signals
Build signals include `SND_MESON_AIU` selecting codec glue and compiling this file into the AIU module. Runtime signals include ACODEC control component registration on GXL-like platforms, valid DAI name translation for ACODEC phandles, source mux changes updating DAPM and register bits, no saturated output with the skew setting, and channel constraints limited to stereo output.
