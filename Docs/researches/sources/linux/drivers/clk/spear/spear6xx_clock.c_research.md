# Research: sources/linux/drivers/clk/spear/spear6xx_clock.c

## Purpose
This file defines the clock tree for SPEAr6xx systems using the legacy SPEAr clock helper layer. It converts fixed oscillators, PLLs, synthesizers, muxes, and gate bits into Linux clocks and publishes aliases for on-chip peripherals.

## Important APIs/Data Structures
The main static data are `pll_rtbl`, `aux_rtbl`, `gpt_rtbl`, and parent-name arrays such as `uart_parents` and `ddr_parents`. Registration uses `clk_register_vco_pll()`, `clk_register_aux()`, `clk_register_gpt()`, generic `clk_register_*()` helpers, and `clk_register_clkdev()` for lookup binding. `_lock` is the shared spinlock protecting register-backed clock operations.

## Control Flow
`spear6xx_clk_init()` is a straight-line initializer. It registers root oscillators, RTC and watchdog clocks, PLL-backed CPU/AHB/APB clocks, UART/FIRDA/CLCD synthesizer chains, GPT synthesizers and muxes, USB gates, and finally AHB/APB peripheral gates. Unlike `spear3xx_clock.c`, there is no machine-family branching; one tree serves the supported SPEAr6xx variants.

## Dependencies
The file depends on the common clock framework, SPEAr-specific helper APIs declared in `<linux/clk/spear.h>`, and a caller-provided `misc_base` MMIO region whose offsets match the hard-coded register map. It also depends on legacy `clkdev` consumer lookup rather than DT clock phandles.

## Integration Points
Peripheral integration is done by aliasing clocks to device IDs like `"d0000000.serial"`, `"e1800000.ehci"`, `"d0200000.i2c"`, and `"f0100000.gpio"`. Internal integration points are the synthesizer outputs feeding muxes such as `uart_mclk`, `firda_mclk`, and `ddr_clk`, which then act as parents for downstream gates.

## Risks
Like the other SPEAr file, registration failures are not checked, so partial initialization is possible. The file mixes fixed-rate assumptions with programmable sources, and the local comments suggest some historical naming drift, for example the `pll3_clk` registration still names `"osc_24m_clk"` as parent even though this file creates `"osc_30m_clk"`. That kind of mismatch is easy to miss because there is no validation here.

## Test/Build Signals
There are no explicit test hooks. Useful signals are successful compilation against the SPEAr clock helpers, correct boot-time initialization, and peripheral ability to resolve their `clkdev` names and toggle rates or gates without lockups.
