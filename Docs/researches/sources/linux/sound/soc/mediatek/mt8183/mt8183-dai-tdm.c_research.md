# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-dai-tdm.c

## Purpose
This file implements the MT8183 TDM output DAI, primarily for HDMI-style multichannel playback. It configures TDM/I2S output modes, HDMI channel muxing, MCLK/BCLK clocks, DAPM supplies, trigger-time enable, and DAI registration.

## Important APIs and data structures
`struct mtk_afe_tdm_priv` stores BCLK id/rate, output mode, clock inversion, MCLK id/multiple/rate/APLL. HDMI mux controls map each HDMI output channel to one of eight source channels through `AFE_HDMI_CONN0`. `mtk_dai_tdm_widgets` defines HDMI channel muxes, `aud_tdm_clk`, `TDM_BCK`, and `TDM_MCK` supplies. `mtk_dai_tdm_hw_params()` computes MCLK/BCLK, TDM word/channel/LRCK fields, channel-pair start mapping, HDMI channel count, and HDMI bit width. `mtk_dai_tdm_trigger()` toggles HDMI output and TDM enable bits.

## Control flow
Registration adds the TDM sub-DAI and allocates `mtk_afe_tdm_priv` with default MCLK multiple 128, BCLK id `MT8183_I2S4_BCK`, and MCLK id `MT8183_I2S4_MCK`. `set_fmt()` records I2S versus DSP_A/TDM output mode and bit/frame clock inversion. `set_sysclk()` validates an explicit output MCLK rate against the selected APLL. In `hw_params`, if no explicit MCLK exists, the driver computes `rate * mclk_multiple`, validates it, computes BCLK from rate, channels per SDATA, and physical width, then writes TDM and HDMI output registers. DAPM events enable or disable MCLK and BCLK through the clock helper. Trigger starts and stops the hardware output gates.

## Dependencies
The file depends on `mt8183-afe-clk.h` for clock/APLL APIs, `mt8183-afe-common.h` for private state and DAI IDs, `mt8183-interconnection.h` for HDMI/memif routes, and `mt8183-reg.h` for TDM/HDMI register fields.

## Integration points
The AFE core calls `mt8183_dai_tdm_register()`. Machine drivers expose a no-PCM `TDM` back end, often connected to an HDMI codec DAI named `i2s-hifi`, and may leave it ignored unless an HDMI codec phandle is present. The HDMI memif in `mt8183-afe-pcm.c` supplies the `HDMI` source stream routed through this TDM DAI.

## Risks
BCLK/MCLK mismatch only logs warnings for some invalid ratios after configuration continues. HDMI channel mux defaults depend on DAPM/control state. Clock supply route names depend on APLL name macros. The TDM private state lives in `dai_priv[MT8183_DAI_TDM]`, so ID alignment is critical.

## Test and build signals
Build signals include all TDM/HDMI register macros and clock APIs resolving. Runtime signals include successful 2-8 channel playback setup, correct HDMI channel count/bit-width programming, TDM start/stop toggling output bits, and pin/codec-level HDMI jack behavior in machine drivers that enable the TDM link.
