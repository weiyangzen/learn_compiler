# Research: sources/linux/drivers/clk/mxs/clk-imx28.c

## Purpose
Registers the i.MX28 clock tree, covering multiple PLLs, reference clocks, bus and peripheral dividers, audio paths, USB PHYs, and Ethernet-related outputs.

## Important APIs/Data Structures
- `mxs_saif_clkmux_select()` is an exported helper that switches the SAIF input crossbar in DIGCTL.
- `clk_misc_init()` establishes required defaults for WFI gating, ENET divider state, SAIF fractional use, ENET sleep, and SSP clock sources.
- `enum imx28_clk` defines the one-cell provider indices spanning roots, selectors, divisors, and gate leaves.
- `mx28_clocks_init()` builds the tree with the shared `mxs_clk_*()` constructors and a few direct `clk_register_gate()` calls.
- `clk_register_clkdev(clks[enet_out], NULL, "enet_out")` adds a non-DT clkdev alias for the external ENET output clock.

## Control Flow
Early OF init maps DIGCTL and CLKCTRL, calls `clk_misc_init()`, registers the root clocks first, then the muxes, dividers, fixed-factor clocks, and final gates. It validates the full array, exposes it via `of_clk_add_provider()`, registers the `enet_out` alias, and enables the same essential subset used to keep the SoC alive.

## Dependencies
Depends on the local MXS helper layer, OF nodes `fsl,imx28-clkctrl` and `fsl,imx28-digctl`, and CCF gate registration for USB PHY and ENET output clocks.

## Integration Points
Serves as the authoritative provider for i.MX28 blocks including SSP, GPMI, EMI, SAIF0/1, LCDIF, FEC, CAN, and USB. The exported `mxs_saif_clkmux_select()` helper is used by SAIF clients that need to rewire input sources.

## Risks
The tree mixes multiple PLLs and two fractional blocks, so a bad parent choice can propagate widely. `mxs_saif_clkmux_select()` accepts only four hardware modes; misuse by callers can produce invalid audio routing even though the clock tree itself registered correctly.

## Test/Build Signals
Build coverage is `CONFIG_SOC_IMX28`. Runtime checks include no registration-failure warnings, working USB/FEC/SAIF consumers, a valid `enet_out` clkdev lookup, and sane clock summaries for the many selector and divider branches.
