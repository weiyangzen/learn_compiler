# Research: sources/linux/sound/soc/mediatek/mt2701/mt2701-afe-clock-ctrl.c

## Purpose
This file implements MT2701 AFE clock discovery, global audio clock enable/disable, I2S path clock control, BT merge-interface clock control, and MCLK source/divider configuration.

## Important APIs/Data Structures
- `base_clks[]` maps `enum audio_base_clock` IDs to device-tree clock names.
- `mt2701_init_clock()` populates `mt2701_afe_private` base clocks, per-I2S selector/divider/MCLK/hopping/ASRC clocks, and optional BT MRG clock.
- `mt2701_afe_enable_clock()` and `mt2701_afe_disable_clock()` control the audio system and AFE enable bits.
- `mt2701_afe_enable_i2s()`, `mt2701_afe_disable_i2s()`, `mt2701_afe_enable_mclk()`, and `mt2701_afe_disable_mclk()` are per-path helpers used by the PCM DAI code.
- `mt2701_mclk_configuration()` selects an MCLK parent from the two PLL domains and sets the divider rate.

## Control Flow
Probe-time code calls `mt2701_init_clock()` before runtime use. Runtime resume enables the base audio clock tree, turns on ASYS timing and AFE DAC, and writes ASRC initialization values. I2S startup/prepare code enables MCLK and path clocks, while shutdown reverses them. MCLK configuration chooses `MT2701_TOP_AUD_MCLK_SRC0` or `MT2701_TOP_AUD_MCLK_SRC1` based on divisibility by `mclk_rate`.

## Dependencies
The implementation depends on `mt2701-afe-common.h`, `mt2701-afe-clock-ctrl.h`, register definitions from `mt2701-reg.h`, Linux common clock APIs, and regmap access through `mtk_base_afe`.

## Integration Points
The platform PCM driver calls these helpers during probe, runtime PM, and DAI operations. Machine drivers set CPU DAI sysclk, which is stored as `mclk_rate` and later consumed by `mt2701_mclk_configuration()`.

## Risks
Clock-name strings must match device tree clock providers exactly. `mt2701_enable_btmrg_clk()` assumes `mrgif_ck` is valid when BT paths are used; platforms without the optional clock must avoid that path. `mt2701_afe_disable_audsys()` disables top A1SYS before A2SYS order differs slightly from the error unwind, so clock dependency assumptions matter.

## Test/Build Signals
Build signals are successful linkage with `mt2701-afe-pcm.o`. Runtime signals include successful `devm_clk_get()` for all required clocks, no clock enable errors during PM resume or stream startup, and correct ASRC/AFE register writes visible through audio playback/capture behavior.
