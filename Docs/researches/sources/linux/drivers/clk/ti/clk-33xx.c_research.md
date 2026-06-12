# Research: sources/linux/drivers/clk/ti/clk-33xx.c

## Purpose
This file describes the AM33xx clock-controller register layout and provides the AM335x/AM33xx boot-time clock initialization routine.

## Important APIs/Data Structures
- Static `omap_clkctrl_reg_data` arrays describe each clock-control register block, including parent clocks, software/hardware supervision, and embedded mux/divider/gate bit data.
- `am3_clkctrl_data[]` is the master address-to-register-table map consumed by the generic TI `clkctrl` code.
- `am33xx_clks[]` provides extra DT aliases for timers, debug clocks, and GPIO debounce clocks.
- `enable_init_clks[]` lists clocks forced on during boot.

## Control Flow
`am33xx_dt_clk_init()` performs a short active sequence around mostly static data:
1. Registers DT aliases.
2. Disables autoidle globally.
3. Adds aliases for legacy users.
4. Enables required boot clocks.
5. Reparents timer3 and timer6 to `sys_clkin_ck` to avoid errata-triggered absent `TCLKIN` parents.
6. Reparents `wdt1_fck` to `clkdiv32k_ick` because the internal RC oscillator is too inaccurate for watchdog timing.

Everything else in the file is declarative register metadata for the generic TI clockctrl layer.

## Dependencies
- Generic TI clockctrl implementation, which consumes `am3_clkctrl_data`.
- DT bindings from `dt-bindings/clock/am3.h`.
- TI alias and autoidle helpers.

## Integration Points
- Supplies the AM33xx-specific register description consumed elsewhere in the TI clock subsystem.
- Encodes board-visible errata workarounds directly in the init function, which means other AM33xx users depend on this file for safe timer and watchdog behavior.

## Risks
- The errata workarounds are subtle and depend on string clock lookups; removing or renaming those clocks can reintroduce hardware faults.
- The clockctrl tables are long and sparse, so register-address mistakes are easy to miss in review.

## Test/Build Signals
- Build signal is successful AM33xx clock-tree compilation and linkage.
- Runtime signals include successful timer probing, correct watchdog timing, and suspend stability via the clocks kept enabled.
- No explicit tests are defined.
