# Research: sources/linux/drivers/clk/ti/clk-43xx.c

## Purpose
This file describes the AM43xx/AM438x clockctrl register layout and provides the AM43xx boot-time clock initialization routine.

## Important APIs/Data Structures
- `am4_clkctrl_data[]` and `am438x_clkctrl_data[]` are address maps for the generic TI clockctrl code; they differ slightly because AM438x omits some blocks such as RTC/GFX entries present in the fuller AM43xx map.
- Numerous `omap_clkctrl_reg_data` and `omap_clkctrl_bit_data` arrays define parents, gates, muxes, and flags for GPIO debounce, USB OTG SS reference clocks, timers, and many L3/L4 peripherals.
- `am43xx_clks[]` supplies DT aliases for timers, GPIO debounce clocks, the sync timer, and USB superspeed reference clocks.

## Control Flow
`am43xx_dt_clk_init()` is the active portion:
1. Registers aliases.
2. Disables autoidle globally.
3. Enables the one required boot clock (`l3-clkctrl:0000:0`) for suspend stability.
4. Adds aliases.
5. Reparents `cpsw_cpts_rft_clk` from its default source to `dpll_core_m5_ck` to avoid PTP clockcheck failures.

Everything else is declarative data for the clockctrl framework.

## Dependencies
- TI generic clockctrl code.
- DT bindings from `dt-bindings/clock/am4.h`.
- TI alias and autoidle helpers.

## Integration Points
- Supplies two related register maps, one for AM43xx and one for AM438x, while sharing the same alias/init path.
- Encodes the CPSW CPTS clock-source workaround directly in the clock init stage, which is important for networking timestamp correctness.

## Risks
- The CPTS reparenting fix depends on exact clock names and only runs in the init path; missing it causes subtle PTP timing errors rather than obvious clock probe failures.
- Register-table maintenance risk is high because the file is largely structured data with SoC variant differences.

## Test/Build Signals
- Build signal is successful AM43xx/AM438x compilation.
- Runtime signals include working suspend and stable PTP/CPTS behavior after the reparenting workaround.
- No dedicated tests are present.
