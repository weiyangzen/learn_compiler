# Research: sources/linux/include/linux/clk/renesas.h

## Purpose
This header exposes Renesas clock and CPG helper interfaces, especially module-stop power domains and RZ/V2H PLL parameter calculation.

## Important APIs/Data Structures
It declares CPG MSTP/MSSR attach and detach hooks, `cpg_mstp_add_clk_domain()`, RZ/G2L DSI divider adjustment, and RZ/V2H PLL helper structures `rzv2h_pll_limits`, `rzv2h_pll_pars`, and `rzv2h_pll_div_pars`. `RZV2H_CPG_PLL_DSI_LIMITS()` initializes common DSI PLL constraints.

## Control Flow
Renesas platform code registers or attaches devices to clock-controlled power domains. PLL users pass requested rates and limits into `rzv2h_get_pll_pars()` or `rzv2h_get_pll_divs_pars()` to derive hardware programming parameters. Disabled configs provide NULL callbacks or false-returning inline stubs.

## Dependencies
It depends on `struct device`, `struct device_node`, `struct generic_pm_domain`, integer types, and configuration options for Renesas clock drivers.

## Integration Points
The header ties Renesas CPG clock domains into generic PM domains and clock driver code, while providing shared PLL calculation contracts for RZ/V2H.

## Risks
Conditional NULL callback macros must be handled by generic PM domain users. PLL limits have many constraints; incorrect min/max fields can produce unsupported frequencies or false negatives.

## Test/Build Signals
Build signals include correct compilation with and without `CONFIG_CLK_RENESAS_CPG_MSTP`, `CONFIG_CLK_RENESAS_CPG_MSSR`, `CONFIG_CLK_RZG2L`, and `CONFIG_CLK_RZV2H`. Runtime signals are successful device attach/detach and PLL parameter selection for target rates.
