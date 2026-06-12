# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-afe-clk.c

## Purpose
This file implements MT8183 AFE clock control. It resolves all named audio clocks, enables and disables the base audio clock tree, manages APLL1/APLL2 muxes and tuners, chooses APLL families by sample rate, and enables per-interface master clocks.

## Important APIs and data structures
The internal clock enum indexes `aud_clks[]`, covering AFE/TML, APLL 22M/24M, APLL tuners, I2S BCLK switches, infra/audio muxes, APLL muxes, I2S M selectors, APLL dividers, and 26 MHz clock. Public functions include `mt8183_init_clock()`, `mt8183_afe_enable_clock()`, `mt8183_afe_disable_clock()`, `mt8183_apll1_enable()`, `mt8183_apll1_disable()`, `mt8183_apll2_enable()`, `mt8183_apll2_disable()`, `mt8183_get_apll_rate()`, `mt8183_get_apll_by_rate()`, `mt8183_get_apll_by_name()`, `mt8183_mck_enable()`, and `mt8183_mck_disable()`. `struct mt8183_mck_div` maps each `MT8183_*_MCK` id to a selector and divider clock.

## Control flow
`mt8183_init_clock()` allocates the clock pointer array in `mt8183_afe_private` and fetches every clock by name. Runtime resume calls `mt8183_afe_enable_clock()`, which enables infra/audio mux/AFE and I2S BCLK switch clocks and sets mux parents to the 26 MHz or system PLL sources. Runtime suspend calls `mt8183_afe_disable_clock()` in reverse. APLL enable paths select APLL mux parents, enable the 22M or 24M clock and tuner, program tuner registers, and set HD engine bits; disable paths clear those bits and restore muxes to 26 MHz. `mt8183_mck_enable()` chooses APLL1 for 44.1 kHz-family rates and APLL2 for 8 kHz-family rates, enables selector/divider clocks, and sets the divider rate.

## Dependencies
This implementation depends on `mt8183-afe-common.h` for platform private state, `mt8183-afe-clk.h` for public IDs, and `mt8183-reg.h` for tuner and HD engine registers. It uses Linux CCF clock APIs and regmap writes through `mtk_base_afe`.

## Integration points
The MT8183 AFE core calls initialization and runtime enable/disable functions. The I2S and TDM DAI files use APLL and MCLK APIs through DAPM supply events and `set_sysclk()`. Machine drivers indirectly drive these clocks by calling CPU DAI `set_sysclk()` or selecting DAI links that route through MCLK/APLL DAPM widgets.

## Risks
Clock names must match device-tree/clock-provider names exactly. APLL mux enable functions ignore the return value from `apll*_mux_setting()` in the public enable wrappers, so mux failures can be masked until later clock operations fail. `MT8183_I2S5_MCK` is explicitly unsupported and returns success without enabling a clock. MCLK rate validation only checks integer divisibility against the selected APLL.

## Test and build signals
Build should catch missing `CLK_*`, `MT8183_*_MCK`, or register macro definitions. Runtime signals are successful `mt8183_init_clock()`, clean runtime resume/suspend, no clock parent/rate warnings during I2S/TDM stream setup, and APLL 22M/24M engine bits toggling only when low-jitter or MCLK routes are active.
