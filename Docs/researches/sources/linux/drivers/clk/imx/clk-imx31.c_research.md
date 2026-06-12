# Research: sources/linux/drivers/clk/imx/clk-imx31.c

## Purpose
Builds the i.MX31 clock tree, including PLL roots, CPU/serial muxing, bus dividers, peripheral clocks, and a set of AHB/IPG gates.

## Important APIs/Data Structures
Uses `clk[clk_max]` and `clk_onecell_data`, along with parent-name arrays for `mcu_main`, `serial_pll`, and `clko` selection. Main logic is split between `_mx31_clocks_init()` and `mx31_clocks_init_dt()`.

## Control Flow
The DT hook maps the CCM node, derives the 26 MHz reference, and invokes `_mx31_clocks_init()`. That routine constructs the tree in dependency order, validates it, registers the CPU clock for `cpu0`, enables `emi_ahb`, registers UART clocks, prints the silicon revision, then the DT hook installs the onecell provider.

## Dependencies
Depends on shared i.MX helper clocks such as PLLv1, muxes, dividers, and gates, plus silicon revision helpers from `soc/imx/revision.h`.

## Integration Points
Provides `fsl,imx31-ccm` clocks to other drivers and exposes a legacy `clkdev` alias for the CPU. The init routine’s explicit `clk_prepare_enable(clk[emi_ahb])` ensures memory-related access stays clocked early.

## Risks
Like the other legacy i.MX files, the tree is hand-written rather than declarative, so enum/order mistakes are costly. There is little local error handling once initialization starts, relying on helper behavior and boot-time diagnostics.

## Test/Build Signals
Runtime signals are successful provider registration, UART clock registration, and correct silicon-revision printout. Failures typically surface as broken peripheral gating or wrong CPU/bus rates.
