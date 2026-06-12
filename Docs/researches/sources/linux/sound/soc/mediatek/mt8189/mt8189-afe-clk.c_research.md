# Research: sources/linux/sound/soc/mediatek/mt8189/mt8189-afe-clk.c

## Purpose

`mt8189-afe-clk.c` implements MT8189 AFE clock control. It owns the clock-name table, master-clock divider mapping, clock prepare/disable wrappers, top clock-gate register helpers, APLL1/APLL2 mux and tuner sequencing, MCLK enable/disable, register-access clock control, always-on peripheral clock enablement, and clock initialization.

## Important APIs and Data Structures

- `struct mt8189_mck_div` maps an MCLK ID to an optional mux-selector clock and a divider clock.
- `mck_div[]` maps I2S input/output, FMI2S, TDMOUT MCLK, and TDMOUT BCK IDs to clock IDs from `mt8189-afe-clk.h`.
- `aud_clks[]` maps `MT8189_CLK_*` enum IDs to DT/CCF clock names such as `top_aud_intbus`, `apll1`, `apll12_div_i2sin0`, `top_i2sout0`, `clk26m`, and `aud_*_peri`.
- Exported/common entry points include `mt8189_afe_enable_clk`, `mt8189_afe_disable_clk`, `mt8189_apll1_enable`, `mt8189_apll1_disable`, `mt8189_apll2_enable`, `mt8189_apll2_disable`, `mt8189_get_apll_rate`, `mt8189_get_apll_by_rate`, `mt8189_get_apll_by_name`, `mt8189_mck_enable`, `mt8189_mck_disable`, `mt8189_afe_enable_main_clock`, `mt8189_afe_disable_main_clock`, `mt8189_afe_enable_reg_rw_clk`, `mt8189_afe_disable_reg_rw_clk`, and `mt8189_init_clock`.
- Internal helpers translate MT8189 audio clock-gate IDs to registers, masks, on-values, and off-values, then apply them through `regmap_update_bits()`.

## Control Flow

Clock initialization allocates `afe_priv->clk`, retrieves every clock named by `aud_clks[]` with `devm_clk_get`, forces APLL muxes back to `clk26m` through `mt8189_afe_disable_apll`, and enables always-on peripheral bus clocks. Register-read/write clock helpers temporarily enable `top_aud_intbus` and `top_aud_h` and parent them to `clk26m`.

APLL enable begins with `apll*_mux_setting(true)`, which enables the APLL mux, parents it to the relevant PLL, enables the engine mux and parents it to the divided PLL, and parents `top_aud_h` to the PLL. The exported APLL enable functions then un-gate the relevant top clock gate and tuner, program tuner fields in `AFE_APLL1_TUNER_CFG` or `AFE_APLL2_TUNER_CFG`, enable frequency tuning, and assert the audio APLL enable bit. Disable reverses this by clearing the audio enable, disabling tuning, gating the tuner/clock, and returning mux parents to `clk26m`.

`mt8189_mck_enable` chooses APLL1 for non-8 kHz-multiple rates and APLL2 for 8 kHz-family rates, enables and parents the optional MCLK selector, enables the divider clock, and sets the divider rate. `mt8189_mck_disable` disables the divider and optional selector.

## Dependencies

The file depends on Linux CCF APIs (`clk_prepare_enable`, `clk_disable_unprepare`, `clk_set_rate`, `clk_set_parent`, `clk_get_rate`, `devm_clk_get`), regmap APIs, MT8189 register definitions, and the shared `mt8189_afe_private` layout from `mt8189-afe-common.h`. It expects the device tree clock names to match `aud_clks[]` exactly and the AFE regmap to expose `AUDIO_ENGEN_CON0`, `AUDIO_TOP_CON4`, and APLL tuner registers.

## Integration Points

DAI drivers call MCLK and APLL helpers when programming I2S, TDM, PCM, and ADDA paths. The AFE PCM/platform driver calls `mt8189_init_clock` during probe and can use main/reg-rw clock helpers around register access or runtime PM transitions. The functions operate on `struct mtk_base_afe` and its `platform_priv`, making the clock subsystem shared by all MT8189 DAI modules.

## Risks

`mt8189_mck_disable` validates only negative IDs and then indexes `mck_div[mck_id]`, so callers must avoid IDs greater than or equal to `MT8189_MCK_NUM`. Some error paths in `mt8189_mck_enable` return after enabling selector or divider clocks without local unwind. `mt8189_afe_enable_top_cg` returns success when `afe->regmap` is null after logging an error, which can hide initialization problems. Shared use of `MT8189_CLK_TOP_MUX_AUDIO_H` by both APLL mux helpers requires careful sequencing if APLL1 and APLL2 users overlap. Clock-name mismatches in DT cause probe failure during `mt8189_init_clock`.

## Test and Build Signals

Build signals include clean compilation with `CONFIG_SND_SOC_MT8189` and successful symbol resolution for exported clock helpers. Runtime signals include successful `devm_clk_get` for every `aud_clks[]` entry, no regmap warnings during top clock-gate updates, APLL1 rates working for 44.1 kHz-family streams, APLL2 rates working for 48 kHz-family streams, stable MCLK/BCLK output for each MCK ID, balanced prepare/disable counts during stream start/stop, and successful suspend/resume or runtime PM cycles.
