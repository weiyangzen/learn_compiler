# Research: sources/linux/drivers/clk/imx/clk-imx1.c

## Purpose
Builds the early i.MX1 clock tree from the CCM block, exposing fixed, PLL, divider, mux, and gate clocks through a onecell provider.

## Important APIs/Data Structures
Uses a flat `clk[IMX1_CLK_MAX]` array plus `clk_onecell_data`. Parent-name arrays `prem_sel_clks` and `clko_sel_clks` describe the two muxes, while the DT init hook is `mx1_clocks_init_dt()`.

## Control Flow
The `CLK_OF_DECLARE` callback maps the CCM registers with `of_iomap()`, instantiates the root and derived clocks in dependency order, validates them with `imx_check_clocks()`, and publishes the onecell provider. The tree includes PLLs, CPU/bus dividers, peripheral dividers, the CLKO mux, and a handful of SCM gates.

## Dependencies
Depends on the broader i.MX clock helper library declared in `clk.h`, DT binding IDs from `imx1-clock.h`, and early OF clock-provider registration.

## Integration Points
Provides clock IDs to other i.MX1 drivers via OF. Some hardcoded base-address/IRQ constants are present but not used in this file’s logic, reflecting historical context from non-DT setups.

## Risks
There is no structured error handling after `BUG_ON(!ccm)`, so malformed DT or partial registration failures are fatal or unchecked. The driver assumes a fixed 16 MHz external clock and 32 kHz low-speed clock if not otherwise obtained through helper wrappers.

## Test/Build Signals
Runtime signals are successful early provider registration and a clean `imx_check_clocks()` pass. Because it is DT-declared, failures surface during early boot rather than deferred probe.
