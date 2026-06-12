# Research: sources/linux/sound/soc/meson/aiu-codec-ctrl.c

## Purpose
This file implements the AIU HDMI codec-control component. It provides I2S/PCM input DAIs and one HDMI output DAI, controls the HDMI clock/data source mux, and exposes the component used to route AIU audio toward the HDMI codec path.

## Important APIs and Data Structures
Important functions are `aiu_hdmi_ctrl_register_component()`, `aiu_codec_ctrl_mux_put_enum()`, and `aiu_hdmi_of_xlate_dai_name()`. The DAI ops are provided by `meson_codec_glue_input_*` for input DAIs and `meson_codec_glue_output_startup()` for the output DAI.

`aiu_hdmi_ctrl_dai_drv[]` defines `CODEC CTRL HDMI I2S IN`, `CODEC CTRL HDMI PCM IN`, and `CODEC CTRL HDMI OUT`. DAPM uses `HDMI CTRL SRC` to choose disabled, PCM, or I2S source values in `AIU_HDMI_CLK_DATA_CTRL`.

## Control Flow
AIU probe always calls `aiu_hdmi_ctrl_register_component()`. The mux put callback checks whether the data source field changed, disconnects the DAPM mux, clears clock and data source fields, writes the new clock/data source, and reconnects DAPM. DAI-name translation delegates to the common AIU translator with component id `AIU_HDMI`.

## Dependencies
The file depends on ASoC DAPM/control/DAI APIs, bitfield helpers, `aiu.h` register offsets, AIU DT binding component ids, and `meson-codec-glue.h`.

## Integration Points
The component shares the parent AIU platform device and regmap with the CPU DAIs. Machine drivers reference its DAIs through OF phandles and route the capture-style HDMI output side to an HDMI codec. It pairs with `aiu.c` DAPM routes that feed AIU encoder outputs toward codec-control inputs.

## Risks
The enum text order is disabled/PCM/I2S, while the route names must match the DAPM source strings exactly. The source update toggles both clock and data fields; partial programming could leave HDMI data and clocks from different sources. All formats are broad codec-glue formats, so downstream constraints must merge correctly with CPU DAI constraints.

## Test and Build Signals
Build signals include AIU module compilation with codec glue. Runtime signals include registration of `AIU HDMI Codec Control`, successful OF DAI translation with `AIU_HDMI`, visible `HDMI CTRL SRC` mux, route switching between PCM and I2S without stale DAPM power, and successful HDMI playback through the selected source.
