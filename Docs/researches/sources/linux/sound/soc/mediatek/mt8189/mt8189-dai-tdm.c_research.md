# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-dai-tdm.c

## Purpose

`mt8189-dai-tdm.c` implements the MT8189 TDM output and DisplayPort transmitter TDM backend DAIs. It configures TDM word length, channel count, BCK/MCLK rates, HDMI output channel mapping, DPTX channel/word settings, DAPM clock supplies, and trigger-time enable/disable of HDMI/TDM/DPTX output blocks.

## Important APIs/Data Structures

- `struct mtk_afe_tdm_priv` stores BCK clock ID/rate, MCLK ID, default MCLK multiple, computed/requested MCLK rate, and selected APLL.
- Helper functions translate PCM params into hardware encodings: `get_tdm_wlen()`, `get_tdm_channel_bck()`, `get_tdm_lrck_width()`, `get_tdm_ch()`, `get_dptx_ch_enable_mask()`, `get_dptx_ch()`, and `get_dptx_wlen()`.
- HDMI mux controls `HDMI_CH0_MUX` through `HDMI_CH7_MUX` select per-channel HDMI output routing via `AFE_HDMI_CONN0`.
- `tdm_out_demux_control` selects `NONE`, `TDMOUT`, or `DPTXOUT` from the `TDM Playback Route` demux.
- `mtk_dai_tdm_widgets[]` defines the TDM demux, BCK/MCK supplies for normal TDM and DPTX, and `TDM_CG`.
- `mtk_dai_tdm_routes[]` connects `HDMI` to TDM or DPTX output, chains BCK to MCK, and gates MCK through APLL1/APLL2 based on private state.
- `mtk_dai_tdm_driver[]` registers playback DAIs `TDM` and `TDM_DPTX`.

## Control Flow

`mt8189_dai_tdm_register()` allocates the sub-DAI container, assigns DAI drivers, controls, widgets, and routes, allocates private state for `TDM` and `TDM_DPTX`, stores those pointers in `afe_priv->dai_priv`, and appends to `afe->sub_dais`. `init_tdm_priv_data()` uses an MCLK multiple of 128 for normal TDM and 256 for DPTX, with both using `MT8189_TDMOUT_BCK` and `MT8189_TDMOUT_MCK`.

`mtk_dai_tdm_hw_params()` validates the DAI ID, computes MCLK if not already set via `set_sysclk`, calculates BCK as rate times channels times physical sample width, and rejects cases where BCK exceeds MCLK or does not divide evenly. It writes `AFE_TDM_CON1` with left alignment, word length, channel count, BCK cycles per channel, and LRCK width. For `TDM_DPTX`, it also programs `AFE_DPTX_CON` channel-enable mask, channel-number selector, and 16/24-bit selector. It writes `AFE_TDM_CON2` to map channel pairs to output starts or zero-fill, then programs HDMI channel count in `AFE_HDMI_OUT_CON0`.

`mtk_dai_tdm_trigger()` enables HDMI output, optional DPTX, and TDM on start/resume, then disables them in reverse on stop/suspend. `mtk_dai_tdm_set_sysclk()` validates output direction and delegates to `mtk_dai_tdm_cal_mclk()`, which selects an APLL and checks divisibility. DAPM clock event handlers enable/disable MCK and BCK using the stored rates.

## Dependencies

The file depends on Linux regmap, ALSA PCM params, ASoC DAPM/control APIs, and local headers `mt8189-afe-clk.h`, `mt8189-afe-common.h`, and `mt8189-interconnection.h`. It uses MT8189 clock helpers for APLL selection and MCLK enable/disable.

## Integration Points

`mt8189-afe-pcm.c` calls `mt8189_dai_tdm_register()` during AFE probe. The machine driver has a `TDM_DPTX_BE` backend link using CPU DAI `TDM_DPTX`, assigns `mt8189_dptx_ops`, and fixes BE format to `S32_LE`. The TDM route source is the HDMI memif DAI, whose memif and custom IRQ handling are owned by `mt8189-afe-pcm.c`. HDMI mux controls let userspace or machine policy route logical HDMI channels.

## Risks

- `mtk_dai_tdm_hw_params()` assumes `tdm_priv` exists after indexing `afe_priv->dai_priv[tdm_id]`; a failed or skipped registration would cause null dereference.
- If `mtk_dai_tdm_cal_mclk()` fails in the auto-MCLK path, its return value is ignored before BCK divisibility checks continue.
- DPTX supports only selector values for exactly two channels or "eight channels"; 4/6 channel enable masks exist, but `get_dptx_ch()` maps them to the 8-channel selector.
- `get_tdm_lrck_width()` subtracts one from physical width without guarding against invalid zero-width formats.
- BCK/MCK event handlers do not propagate errors from `mt8189_mck_enable()`.
- TDM and DPTX private states use the same BCK/MCK IDs, so concurrent normal TDM and DPTX use would need careful clock-rate compatibility.

## Test/Build Signals

Build should confirm both `TDM` and `TDM_DPTX` DAIs register and the exported registration hook links from the platform driver. Runtime checks should cover 2/4/6/8 channel hw_params, 16/24/32-bit formats, explicit and auto MCLK selection, DPTX BE 32-bit fixup, HDMI channel mux controls, trigger start/stop register transitions, and DAPM routes from `HDMI` through `TDM Playback Route` to `TDM_DPTX`.
