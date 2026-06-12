# Research: sources/linux/drivers/clk/mxs/clk-imx23.c

## Purpose
Describes the full i.MX23 clock tree, including PLL roots, reference clocks, muxes, dividers, fixed-factor clocks, and gate clocks, and publishes them as a one-cell OF provider.

## Important APIs/Data Structures
- Static MMIO bases `clkctrl` and `digctrl` back all register offsets in this file.
- `clk_misc_init()` programs mandatory boot-time clock-control defaults such as WFI gating, SAIF fractional enablement, and SSP source selection.
- `enum imx23_clk` gives stable indices into `clks[]` and the exported `clk_onecell_data`.
- `mx23_clocks_init()` instantiates the entire tree via `mxs_clk_fixed()`, `mxs_clk_pll()`, `mxs_clk_ref()`, `mxs_clk_mux()`, `mxs_clk_div()`, `mxs_clk_frac()`, and gate registration helpers.
- `clks_init_on[]` lists clocks that are force-enabled after provider registration.

## Control Flow
The `CLK_OF_DECLARE()` hook maps the clock-control and DIGCTL blocks, applies `clk_misc_init()`, registers each clock in dependency order from roots to leaves, validates that no registration returned an error, then exposes the `clks[]` array through `of_clk_add_provider()`. Finally it enables the always-on subset such as CPU, HBUS, XBUS, EMI, and UART.

## Dependencies
Depends on the local MXS helper layer, DT lookup of both `fsl,imx23-clkctrl` and `fsl,imx23-digctl`, and standard CCF registration helpers for the USB PHY gate.

## Integration Points
Supplies clocks to nearly all i.MX23 device drivers through DT names like `ssp`, `gpmi`, `saif`, `lcdif`, and `usb`. The exported tree also relies on DIGCTL for the USB gate and on fixed-factor clocks for RTC and LRADC-style consumers.

## Risks
`clk_misc_init()` mutates hardware defaults before the full tree exists, so wrong bit definitions can destabilize boot early. The file assumes a strict registration order and uses a flat index enum; any mismatch between indices and consumer expectations breaks OF lookups system-wide.

## Test/Build Signals
Build coverage is `CONFIG_SOC_IMX23`. Runtime signals include no "i.MX23 clk ... register failed" messages, correct root and bus rates in `clk_summary`, functional SSP/SAIF/LCDIF consumers, and successful boot with the forced-on clocks enabled.
