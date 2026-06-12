# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-dai-i2s.c

## Purpose

This file implements MT8192 I2S and CONNSYS I2S DAI support. It defines per-I2S private state, low-jitter controls, MCLK/APLL DAPM supplies, I2S routing, shared-clock relationships, hardware parameter programming, CONNSYS ASRC setup, and I2S DAI registration.

## Important APIs/Data Structures

`struct mtk_afe_i2s_priv` stores the DAI ID, active rate, low-jitter flag, optional shared I2S provider, MCLK ID/rate, and selected APLL. The file registers controls such as `I2S0_HD_Mux` through `I2S9_HD_Mux`, DAPM widgets for I2S inputs/outputs, APLL supplies, MCLK supplies, dummy muxes, tiny connection muxes, and loopback muxes.

Important callbacks include `mt8192_i2s_hd_get()`, `mt8192_i2s_hd_set()`, `mtk_i2s_en_event()`, `mtk_apll_event()`, `i2s_out_tinyconn_event()`, `mtk_mclk_en_event()`, `mtk_dai_connsys_i2s_hw_params()`, `mtk_dai_connsys_i2s_trigger()`, `mtk_dai_i2s_config()`, `mtk_dai_i2s_set_sysclk()`, and `mt8192_dai_i2s_set_share()`.

## Control Flow

Registration adds the I2S DAI drivers, controls, widgets, routes, and initializes per-I2S private data using `mt8192_dai_set_priv()`. `hw_params` for normal I2S records the rate and writes the appropriate `AFE_I2S_CON*` register with rate code, I2S format, word length, and special pad or update-word settings. If a DAI shares another I2S clock, configuration recurses to the shared provider.

`set_sysclk()` validates output-clock direction, chooses APLL by requested frequency, verifies divisibility, and stores MCLK rate/APLL in private state. DAPM routes then conditionally power APLL and MCLK supplies; MCLK events call `mt8192_mck_enable()` and `mt8192_mck_disable()`. I2S enable events request/release GPIO pins. CONNSYS I2S `hw_params` configures proxy I2S and ASRC calibration registers, while trigger start/stop enables or disables I2S, ASRC, and calibration bits.

## Dependencies

The file depends on ASoC DAPM/control APIs, regmap, PCM params helpers, clock helpers from `mt8192-afe-clk.c`, GPIO helpers from `mt8192-afe-gpio.c`, rate transforms from `mt8192-afe-control.c`, and interconnection constants from `mt8192-interconnection.h`.

## Integration Points

`mt8192_dai_i2s_register()` is called by platform probe through the DAI registration callback array. Machine drivers can call exported `mt8192_dai_i2s_set_share()` to describe shared I2S clocks. DAPM routes connect memifs and internal outputs to playback I2S DAIs and route capture I2S DAIs into memif paths.

## Risks

Many route connection predicates rely on widget names matching I2S prefixes. Name drift can break low-jitter, MCLK, APLL, or sharing behavior. `set_sysclk()` updates a shared DAI only when `share_i2s_id > 0`, so sharing with ID zero is not propagated by that branch. Recursive shared configuration assumes no sharing cycles. CONNSYS ASRC programming uses fixed magic values by rate and should be validated on hardware.

## Test/Build Signals

Build validation should catch missing route/control names and register fields. Runtime tests should start capture and playback on each I2S DAI, toggle low-jitter controls, request MCLKs from both 44.1 kHz and 48 kHz families, exercise shared I2S relationships, and test CONNSYS I2S trigger start/stop with ASRC enabled.
