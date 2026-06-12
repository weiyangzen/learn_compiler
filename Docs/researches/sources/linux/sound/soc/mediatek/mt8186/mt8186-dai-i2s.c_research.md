# Research: sources/linux/sound/soc/mediatek/mt8186/mt8186-dai-i2s.c

## Purpose
This file implements MT8186 I2S and CONNSYS I2S DAI support. It defines DAI drivers, DAPM routing, low-jitter controls, MCLK/APLL supply handling, shared-clock routing between I2S ports, CONNSYS ASRC programming, and per-I2S register configuration.

## Important APIs/Data Structures
- `struct mtk_afe_i2s_priv` stores DAI ID, active sample rate, low-jitter state, master flag, shared I2S ID, MCLK ID/rate, and selected APLL.
- `mt8186_dai_i2s_register()` registers five DAIs: `CONNSYS_I2S`, `I2S0`, `I2S1`, `I2S2`, and `I2S3`.
- `mt8186_dai_i2s_set_share()` exports shared-clock setup by recording the main I2S DAI ID in the secondary port private state.
- `mtk_dai_i2s_controls[]` exposes `I2S*_HD_Mux` controls for low-jitter mode.
- DAPM route predicates such as `mtk_afe_i2s_share_connect()`, `mtk_afe_i2s_hd_connect()`, `mtk_afe_i2s_apll_connect()`, `mtk_afe_i2s_mclk_connect()`, and `mtk_afe_mclk_apll_connect()` dynamically decide whether supplies are part of a path.

## Control Flow
Registration installs controls, widgets, routes, and private state copied from `mt8186_i2s_priv[]`. Normal I2S `hw_params` calls `mtk_dai_i2s_config()`, which stores the rate, transforms it to the hardware mode, writes the proper `AFE_I2S_CON*` register, and recursively configures any shared main I2S port. `set_sysclk` validates an output MCLK against the selected APLL and records `mclk_rate` and `mclk_apll`; shared ports inherit the same values.

CONNSYS I2S uses separate ops. Its `hw_params` writes `AFE_CONNSYS_I2S_CON`, enables ASRC mode, chooses the ASRC frequency word for 44.1 kHz, 32 kHz, or default 48 kHz behavior, and programs calibration registers. Its trigger callback enables/disables I2S, calibrator, ASRC, and `afe_priv->dai_on[dai->id]`.

DAPM supply events request/release GPIO state for each I2S block, enable/disable MCLKs, and enable/disable APLL1/APLL2 according to route predicates and low-jitter/MCLK state.

## Dependencies
The file depends on regmap, ALSA PCM parameter helpers, `mt8186-afe-clk.h` for APLL/MCLK helpers, `mt8186-afe-gpio.h` for pin control requests, `mt8186-afe-common.h` for DAI IDs/private data/register macros, and `mt8186-interconnection.h` for route bit IDs.

## Integration Points
`mt8186-mt6366.c` calls `mt8186_dai_i2s_set_share()` to share I2S1 with I2S0 for headset paths and I2S2 with I2S3 for HDMI. Backend machine links named `I2S0` through `I2S3` and `CONNSYS_I2S` bind to the DAI names defined here. Routes also connect playback/capture memifs, DSP virtual paths, PCM loopback, SRC output, gain output, ADDA uplink, and dummy widgets for codec-less activation.

## Risks
Name-based dispatch is central: private-state lookup, DAPM predicates, and APLL/MCLK decisions depend on widget/control names starting with `I2S0` through `I2S3`. The recursive shared-I2S configuration can misbehave if a cycle is ever introduced. `set_sysclk` propagates shared MCLK only when `share_i2s_id > 0`, so sharing with DAI ID zero would not propagate by that branch. CONNSYS ASRC setup hardcodes several calibration values and handles rate-specific frequency words only for a small set of cases.

## Test/Build Signals
Compile coverage should catch missing register macros, DAI IDs, and clock/GPIO helpers. Runtime signals include visibility of four `I2S*_HD_Mux` controls, correct DAPM enable order for APLL, MCLK, HD, and I2S supplies, successful stream startup on each I2S DAI, and trigger-time regmap transitions for `CONNSYS_I2S`.
