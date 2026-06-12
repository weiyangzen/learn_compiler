# Research: sources/linux/sound/soc/mediatek/mt8192/mt8192-afe-clk.c

## Purpose

This file implements MT8192 AFE clock discovery, parent selection, APLL enablement, and master-clock programming. It is the shared clock service used by the platform runtime PM path and by I2S/TDM DAPM events that need APLL-backed MCLK or BCLK outputs.

## Important APIs/Data Structures

`aud_clks[CLK_NUM]` maps the clock IDs from `mt8192-afe-clk.h` to device-tree clock names consumed by `devm_clk_get()`. The public APIs are `mt8192_init_clock()`, `mt8192_afe_enable_clock()`, `mt8192_afe_disable_clock()`, `mt8192_apll1_enable()`, `mt8192_apll1_disable()`, `mt8192_apll2_enable()`, `mt8192_apll2_disable()`, `mt8192_mck_enable()`, `mt8192_mck_disable()`, and helpers for APLL selection by rate or name.

The local `struct mt8192_mck_div` table binds each `MT8192_I2S*_MCK` or `MT8192_I2S4_BCK` ID to a mux clock, divider clock, and legacy divider register metadata. The active implementation uses common clock framework calls, while several register fields are retained for older or future non-CCF programming.

## Control Flow

`mt8192_init_clock()` allocates `afe_priv->clk`, retrieves each clock by name, and looks up `apmixedsys`, `topckgen`, and `infracfg` regmaps through phandles. `mt8192_afe_enable_clock()` enables infra/audio clocks, sets the audio and internal bus muxes to 26 MHz defaults, sets `top_mux_audio_h` to APLL2, and enables `CLK_AFE`. Runtime suspend reverses this through `mt8192_afe_disable_clock()`.

APLL enable flows call `apll1_mux_setting()` or `apll2_mux_setting()`, enable the 22M/24M and tuner clocks, program tuner registers, and set `AFE_HD_ENGEN_ENABLE`. Disable flows clear the engine bit, disable the tuner and fixed clocks, and return muxes to `CLK_CLK26M`.

`mt8192_mck_enable()` chooses APLL1 for 44.1 kHz families and APLL2 for 8 kHz multiples, enables the mux/divider clocks, sets the mux parent, then sets the divider clock rate. `mt8192_mck_disable()` disables the divider and optional mux.

## Dependencies

The file depends on Linux CCF (`clk_prepare_enable()`, `clk_set_parent()`, `clk_set_rate()`), regmap, syscon phandles, and register definitions from `mt8192-reg.h` through `mt8192-afe-common.h`. It relies on `struct mt8192_afe_private` fields defined in `mt8192-afe-common.h`.

## Integration Points

`mt8192-afe-pcm.c` calls init/enable/disable from probe and runtime PM. `mt8192-dai-i2s.c` and `mt8192-dai-tdm.c` call the APLL and MCLK helpers from DAPM supply events and `set_sysclk()` validation paths. The APLL rate helpers encode the driver-wide rule that 48 kHz families use APLL2 and 44.1 kHz families use APLL1.

## Risks

Several error paths return without unwinding clocks already enabled earlier in the same function, so partial enablement is possible after a failed parent/rate operation. `mt8192_init_clock()` stores `NULL` for missing clocks but later code does not consistently guard against `NULL` before CCF calls, making device-tree clock completeness important. `mt8192_get_apll_by_name()` defaults to APLL2 for any non-APLL1 string, so invalid names can silently select APLL2.

## Test/Build Signals

Build coverage should catch unresolved clock IDs and register names. Runtime validation requires a device tree with all named clocks and phandles. Useful boot or stream signals include absence of `clk_prepare_enable`, `clk_set_parent`, and `clk_set_rate` errors, correct runtime suspend/resume behavior, and successful I2S/TDM MCLK generation for both 44.1 kHz and 48 kHz rate families.
