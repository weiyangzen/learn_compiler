# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.c

## Purpose
This file implements the A100 PRCM CCU driver, covering the always-on R-domain clock and reset controller. It exports the R-CPUS root, derived AHB/APB buses, a small PWM/UART/I2C/IR set, and the reset lines paired with those peripherals.

## Important APIs/data structures
- Parent descriptions `cpus_r_apb2_parents`, `cpus_r_apb2_predivs`, and `r_apb1_pwm_clk_parents` define selectable ancestry and variable prediv behavior.
- `struct ccu_div` instances `r_cpus_clk`, `r_apb1_clk`, and `r_apb2_clk` model the programmable bus roots.
- Gate and mux definitions create exported peripheral clocks such as `r-apb1-pwm`, `r-apb2-uart`, and `r-apb1-ir-rx`.
- `sun50i_a100_r_ccu_clks`, `sun50i_a100_r_hw_clks`, `sun50i_a100_r_ccu_resets`, and `sun50i_a100_r_ccu_desc` are the registration tables.

## Control flow
Probe is straightforward: map registers, then call `devm_sunxi_ccu_probe()` with the descriptor. Unlike the main A100 CCU driver, this PRCM driver performs no pre-registration hardware fixups or notifier setup.

## Dependencies
The driver depends on the SUNXI CCU framework pieces for dividers, muxes, gates, and resets; the platform driver core; and index bindings from `ccu-sun50i-a100-r.h`.

## Integration points
Integration occurs through the device-tree compatible `allwinner,sun50i-a100-r-ccu`, the onecell clock provider indexed by R-domain dt-bindings, and the reset-controller export described by `sun50i_a100_r_ccu_resets`.

## Risks
The variable-predivider modeling in the root clocks is the main subtlety; if the mux/prediv table does not match hardware semantics, derived bus rates will be wrong. Because the driver assumes sane reset defaults, any firmware mismatch in the PRCM block could surface only at runtime.

## Test/build signals
Build signals include successful enablement under `CONFIG_SUN50I_A100_R_CCU`. Runtime signals are probe success for the PRCM compatible and correct visibility and behavior of the exported R-domain clocks and resets.
