# Research: sources/linux/sound/soc/sof/mediatek/mt8195/mt8195-clk.c

## Purpose
This file manages MT8195 ADSP clock acquisition, parent selection, enable, and disable sequencing for the SOF platform driver.

## Important APIs/Data Structures
Public APIs are `mt8195_adsp_init_clock()`, `adsp_clock_on()`, and `adsp_clock_off()`. `adsp_clks[]` maps `CLK_TOP_ADSP`, `CLK_TOP_CLK26M`, `CLK_TOP_AUDIO_LOCAL_BUS`, `CLK_TOP_MAINPLL_D7_D2`, `CLK_SCP_ADSP_AUDIODSP`, and `CLK_TOP_AUDIO_H` to clock names. `adsp_default_clk_init()` sets parent clocks and toggles enable state.

## Control Flow
Initialization allocates and retrieves all clock handles. Clock-on sets `adsp_sel` parent to `clk26m`, `audio_local_bus` parent to `mainpll_d7_d2`, `audio_h` parent to `clk26m`, then enables clocks in dependency order. Each failure path disables previously enabled clocks. Clock-off disables clocks in reverse order through the same default init helper.

## Dependencies
It depends on the Linux clock framework, string choice helper for logging, `adsp_helper.h`, MT8195 clock enum definitions, and SOF private data.

## Integration Points
`mt8195_dsp_probe()`, suspend, resume, remove, and error paths use these functions around ADSP register and SRAM access.

## Risks
Clock parent choices are platform-specific; wrong parents can make DSP timing unstable. The `clk26m_ck` clock is retrieved but not enabled directly, only used as a parent. Device tree clock names and topology must match the array.

## Test/Build Signals
Runtime signals include successful clock lookup, no parent-set or enable failure logs, firmware boot after clock-on, and clean clock-off during suspend/remove.
