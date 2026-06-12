# Research: sources/linux/sound/soc/mediatek/mt6797/mt6797-afe-clk.c

## Purpose
This file implements MT6797 AFE clock lookup and runtime enable/disable for the platform driver.

## Important APIs/Data Structures
- The local clock enum indexes infra audio, 26 MHz audio, top audio mux, audio bus mux, two syspll parents, and top 26 MHz clock.
- `aud_clks[]` maps enum IDs to clock-provider names.
- `mt6797_init_clock()` allocates `afe_priv->clk` and resolves every clock with `devm_clk_get()`.
- `mt6797_afe_enable_clock()` enables infra/audio clocks and top muxes, then parents `top_mux_audio` to `top_clk26m_clk`.
- `mt6797_afe_disable_clock()` disables the clocks in reverse-ish order.

## Control Flow
Probe calls `mt6797_init_clock()`. Runtime resume calls `mt6797_afe_enable_clock()`, enabling infra, 26 MHz, audio mux, setting its parent, then enabling the audio bus mux. Runtime suspend calls the disable helper.

## Dependencies
It depends on Linux clock APIs, `mt6797-afe-common.h`, and `mt6797-afe-clk.h`. Clock names must match the DT clock bindings.

## Integration Points
`mt6797-afe-pcm.c` calls these helpers from probe and runtime PM. The private clock array is stored in `struct mt6797_afe_private`.

## Risks
The error path in `mt6797_afe_enable_clock()` returns `0` after cleanup instead of the failing `ret`, which can hide clock enable failures from runtime PM. Parent selection is fixed to 26 MHz and may be board/SoC policy-sensitive.

## Test/Build Signals
Build success confirms symbol availability to the platform driver. Runtime signals include successful clock lookup, no dev_err clock messages, and working AFE resume/suspend.
