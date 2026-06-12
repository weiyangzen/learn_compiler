# Research: sources/linux/drivers/clk/imx/clk-imx25.c

## Purpose
Defines the large i.MX25 CCM clock tree, including CPU/bus roots, sixteen peripheral divider channels, many IPG/AHB gates, CLKO export, and revision-aware initialization details.

## Important APIs/Data Structures
Uses an enum-backed `clk[clk_max]` array and `clk_onecell_data`. Key helpers are `__mx25_clocks_init()` for register-level construction and `mx25_clocks_init_dt()` for DT entry.

## Control Flow
The DT hook maps the CCM registers and delegates to `__mx25_clocks_init()`. That routine builds the tree in dependency order, validates it with `imx_check_clocks()`, force-enables `emi_ahb`, retargets GPT’s source to AHB by changing `per5_sel`, sets a default CLKO parent to `ipg`, registers UART clocks, and prints the silicon revision before the provider is installed.

## Dependencies
Depends on the shared i.MX clock helper library, DT/IRQ/revision helpers, and `soc/imx/revision.h` for the silicon banner.

## Integration Points
Provides the onecell clock provider for `fsl,imx25-ccm` and integrates with UART registration helpers plus board-level CLKO expectations. Many peripheral drivers rely on the fixed enum indices declared here.

## Risks
The file is large and table-free, so mistakes in enum ordering or per-clock registration lines have high maintenance risk. It performs policy actions during init, such as changing GPT source and CLKO default, which can surprise board code if assumptions differ.

## Test/Build Signals
Useful runtime signals are successful provider registration, expected UART clock aliases, and correct peripheral operation across AHB/IPG/per clocks. The printed silicon revision confirms the driver ran to completion.
