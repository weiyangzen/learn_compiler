# Research: sources/linux/sound/soc/mediatek/mt8183/mt8183-dai-i2s.c

## Purpose
This file implements MT8183 I2S DAIs I2S0, I2S1, I2S2, I2S3, and I2S5. It handles hardware format/rate programming, low-jitter controls, MCLK/APLL DAPM integration, optional shared clocks between I2S ports, and the interconnect routes from memory/capture sources to I2S outputs.

## Important APIs and data structures
`struct mtk_afe_i2s_priv` stores per-I2S state: DAI id, current rate, low-jitter enable, shared-I2S provider id, MCLK id/rate/APLL, and EIAJ/I2S format selection. `mtk_dai_i2s_controls` exposes low-jitter controls such as `I2S0_HD_Mux`. `mtk_dai_i2s_widgets` defines I2S channel mixers, enable supplies, low-jitter supplies, MCLK supplies, and APLL supplies. `mtk_dai_i2s_routes` ties I2S endpoints to channel mixers, share-clock supplies, HD supplies, MCLK supplies, and APLL supplies. `mt8183_dai_i2s_set_share()` is exported so machine drivers can make a secondary I2S consume a main I2S clock.

## Control flow
Registration adds the I2S sub-DAI block and allocates private state for each I2S ID. In `hw_params`, `mtk_dai_i2s_config()` computes the rate register value, word length, and format, writes the correct `AFE_I2S_CON*` register for the DAI, stores the runtime rate, and recursively configures the shared provider if needed. `set_sysclk()` validates output direction and APLL divisibility, then stores the requested MCLK rate/APLL and mirrors it to the shared I2S provider. `set_fmt()` records I2S versus left-justified/EIAJ. DAPM events enable and disable APLL and MCLK clocks through `mt8183-afe-clk.c`.

## Dependencies
The file depends on `mt8183-afe-clk.h` for APLL/MCLK helpers, `mt8183-afe-common.h` for DAI IDs/private state, `mt8183-interconnection.h` for interconnect input numbers, and `mt8183-reg.h` for register fields. Machine drivers depend on the exported `mt8183_dai_i2s_set_share()` symbol.

## Integration points
The AFE core includes this sub-DAI through `mt8183_dai_i2s_register()`. Board drivers use CPU DAIs named `I2S0`, `I2S1`, `I2S2`, `I2S3`, and `I2S5`; they call `set_sysclk()` indirectly in BE `hw_params` and use `mt8183_dai_i2s_set_share()` in init callbacks for Bluetooth and headset/amplifier sharing.

## Risks
DAPM route predicates depend on widget names matching I2S names and APLL name macros. `set_sysclk()` uses `if (share_i2s_id > 0)`, so sharing to ID 0 is not mirrored by that branch. Recursive shared I2S configuration needs acyclic share relationships. I2S5 MCLK is unsupported in the clock helper, so MCLK requests for I2S5 do not actually enable a divider.

## Test and build signals
Build signals include successful export and use of `mt8183_dai_i2s_set_share()`. Runtime signals include low-jitter controls, correct `set_fmt()` behavior for I2S and left-justified links, valid MCLK/APLL selection for 44.1 kHz and 48 kHz families, and working shared-clock machine-driver paths such as I2S5 to I2S0 and I2S2 to I2S3.
