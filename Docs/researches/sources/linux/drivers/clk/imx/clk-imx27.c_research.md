# Research: sources/linux/drivers/clk/imx/clk-imx27.c

## Purpose
Constructs the i.MX27 clock tree, with revision-sensitive CPU/AHB/IPG divider layout, many peripheral gates, CLKO routing, and fixed handling of the external oscillator source.

## Important APIs/Data Structures
Uses `clk[IMX27_CLK_MAX]` plus `clk_onecell_data`, with parent-name arrays for MPLL, CPU, VPU, SSI, and CLKO muxes. Core logic lives in `_mx27_clocks_init()`; DT setup is `mx27_clocks_init_dt()`.

## Control Flow
The DT hook scans `fixed-clock` nodes for a `fsl,imx-osc26m` compatible to override the default 26 MHz reference, maps CCM, then calls `_mx27_clocks_init()`. Initialization builds the clock tree, adapts divider layout based on `mx27_revision()`, validates clocks, registers `cpu_div` to `cpu0`, force-enables `emi_ahb_gate`, registers UART clocks, prints the silicon revision, and finally publishes the provider.

## Dependencies
Depends on shared i.MX clock helpers, DT scanning, silicon revision helpers, and `imx27-clock.h` binding IDs.

## Integration Points
Exposes a onecell provider for `fsl,imx27-ccm` and also creates a `clkdev` mapping for the CPU clock consumer name `cpu0`. External oscillator DT description directly affects the base reference for the whole tree.

## Risks
Revision-dependent bit layouts make this driver sensitive to wrong silicon identification. The manual per-clock construction is long and repetitive, increasing the chance of subtle copy/paste errors in gate indices or parent choices.

## Test/Build Signals
Runtime signals are correct revision banner output, valid CPU clockdev registration, and healthy operation of gated peripherals across both pre-2.0 and 2.0+ silicon.
