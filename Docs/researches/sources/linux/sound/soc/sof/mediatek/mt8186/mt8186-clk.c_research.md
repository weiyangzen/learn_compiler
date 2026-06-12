# Research: sources/linux/sound/soc/sof/mediatek/mt8186/mt8186-clk.c

## Purpose
This file manages MT8186 ADSP clocks for SOF. It obtains required clock handles, enables/disables them in order, and programs ADSP internal clock and UART control registers when the DSP clock domain is active.

## Important APIs/Data Structures
Public APIs are `mt8186_adsp_init_clock()`, `mt8186_adsp_clock_on()`, and `mt8186_adsp_clock_off()`. The local `adsp_clks[]` maps `CLK_TOP_AUDIODSP` and `CLK_TOP_ADSP_BUS` enum IDs to device-tree clock names. It uses `struct adsp_priv->clk`.

## Control Flow
Initialization allocates the clock pointer array and retrieves each clock with `devm_clk_get()`. Clock-on enables `audiodsp`, then `adsp_bus`; if the second enable fails, it disables the first. After enabling, it writes ADSP clock enable bits and UART control bits. Clock-off clears those registers and disables clocks in reverse order.

## Dependencies
It depends on Linux common clock framework, MT8186 register definitions, SOF DSP write helpers from `ops.h`, and `adsp_helper.h` private data.

## Integration Points
`mt8186_dsp_probe()`, resume, suspend, remove, and error paths call these functions to wrap register access and DSP execution in the correct clock state.

## Risks
Clock names must match device tree. Register writes require valid DSP bars and clocks already enabled. Failed probe after clocks are enabled must call clock-off to avoid leaks; the platform file does this in error paths.

## Test/Build Signals
Runtime signals include successful `devm_clk_get()` for both clocks, no clock enable failure logs, and ADSP register writes taking effect before boot sequence.
