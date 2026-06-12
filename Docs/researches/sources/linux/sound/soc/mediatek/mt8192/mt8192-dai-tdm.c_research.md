# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-dai-tdm.c

## Purpose

This file implements the MT8192 TDM playback DAI, primarily for HDMI-style multichannel output. It handles TDM private state, HDMI channel muxes, MCLK/BCLK enablement, DAI format selection, sysclk validation, TDM register programming, GPIO selection, and DAI registration.

## Important APIs/Data Structures

`struct mtk_afe_tdm_priv` stores TDM ID, BCK/MCLK IDs, BCK and MCLK rates, output mode, clock inversion flags, MCLK multiple, and selected APLL. Helper functions derive word length, channel BCK cycles, LRCK width, encoded channel count, fixed-up channel count, and channels per serial data line.

The file defines HDMI channel mux controls for channels 0 through 7, DAPM supplies `TDM_EN`, `TDM_BCK`, and `TDM_MCK`, and routes from the `HDMI` memif through the muxes to `TDM`. The DAI ops are `mtk_dai_tdm_hw_params()`, `mtk_dai_tdm_set_sysclk()`, and `mtk_dai_tdm_set_fmt()`.

## Control Flow

Registration allocates a sub-DAI, publishes the TDM driver, widgets, and routes, initializes `mtk_afe_tdm_priv` with a default 512x MCLK multiple, `MT8192_I2S4_BCK`, `MT8192_I2S4_MCK`, and stores it in `afe_priv->dai_priv[MT8192_DAI_TDM]`.

`set_fmt()` records I2S, DSP_A, or DSP_B output mode and BCLK/LRCK inversion choices. `set_sysclk()` validates the requested output MCLK through `mtk_dai_tdm_cal_mclk()`, which chooses APLL by rate family and checks divisibility. `hw_params()` calculates default MCLK when needed, calculates BCK from rate, format width, and channels per sdata, warns on impossible clock ratios, writes `AFE_TDM_CON1` for format/width/channel mode, writes `AFE_TDM_CON2` for output channel start pairs, and updates HDMI channel count.

DAPM supply events request/release TDM GPIO and enable/disable MCLK and BCK through the common MCLK helpers.

## Dependencies

The file depends on regmap, ALSA PCM params, clock helpers from `mt8192-afe-clk.c`, GPIO helpers from `mt8192-afe-gpio.c`, shared IDs/registers from `mt8192-afe-common.h`, and HDMI/interconnection definitions from `mt8192-interconnection.h`.

## Integration Points

`mt8192_dai_tdm_register()` is called by the platform probe callback array. TDM relies on the HDMI memif declared in `mt8192-afe-pcm.c`; that memif uses `MT8192_IRQ_31`. TDM MCLK and BCK reuse the MT8192 MCK clock infrastructure and APLL route widgets.

## Risks

`get_tdm_id_by_name()` always returns `MT8192_DAI_TDM`, which is fine for one TDM DAI but not extensible. Clock ratio failures in `hw_params()` are warnings rather than hard errors, so invalid BCK/MCLK relationships may continue. If `mclk_rate` is retained across streams, later streams may reuse an explicit or previous rate unless reset by DAPM MCLK power-down. HDMI mux defaults must route channels correctly for multichannel playback.

## Test/Build Signals

Build should validate all TDM and HDMI register fields. Runtime tests should cover 2, 4, 6, and 8 channel playback, 16/24/32-bit formats, I2S and DSP_A/B formats, inversion modes, explicit and default sysclk paths, APLL1/APLL2 rate families, and clean GPIO/MCLK/BCK enable-disable sequencing.
