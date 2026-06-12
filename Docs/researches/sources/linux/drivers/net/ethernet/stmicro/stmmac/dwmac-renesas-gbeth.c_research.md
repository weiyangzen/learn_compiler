# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-renesas-gbeth.c

## Purpose
This file is the Renesas GBETH/GMAC DWMAC glue layer. It defines compatible-specific clock sets, optional reset ownership, TX clock-rate control, hardware timestamp latency flags, split header disable flags, and optional MIIC PCS integration before registering with stmmac.

## Important APIs/data structures
`struct renesas_gbeth_of_data` describes clock names, number of clocks, stmmac flags, reset handling, TX clock-rate callback need, and PCS presence. `struct renesas_gbeth` stores match data, stmmac platform data, reset control, and device. PCS callbacks are `renesas_gmac_pcs_init()`, `renesas_gmac_pcs_exit()`, and `renesas_gmac_select_pcs()`. Clock/reset lifecycle is handled by `renesas_gbeth_init()` and `renesas_gbeth_exit()`.

## Control flow
Probe gets stmmac resources, parses DT, allocates private state, loads compatible data, allocates and populates `clk_bulk_data`, gets all clocks, finds the `tx` clock, optionally gets an exclusive reset, installs init/exit and optional PCS callbacks, sets flags and `set_clk_tx_rate` if required, and calls `devm_stmmac_pltfr_probe()`.

## Dependencies
Dependencies are named clocks (`tx`, plus `tx-180`, `rx`, `rx-180` for GBETH variants), optional reset control, `pcs-handle` for MIIC PCS variants, stmmac platform helpers, and the `pcs-rzn1-miic` library. Compatibles include `renesas,r9a08g046-gbeth`, `renesas,r9a09g077-gbeth`, and `renesas,rzv2h-gbeth`.

## Integration points
Stmmac sees clock bulk data in `plat_dat->clks`, `clk_tx_i`, `init`, `exit`, `bsp_priv`, optional `set_clk_tx_rate`, flags for TX LPI clock capability and timestamp latency correction, and optional phylink PCS callbacks.

## Risks
The glue driver owns reset only for variants marked `handle_reset`; mixing reset ownership with core reset handling would cause ordering bugs. Missing `tx` clock fails probe even when bulk clock acquisition succeeded. PCS creation depends on a valid `pcs-handle` and MIIC support. Clock names differ by compatible, so binding accuracy is critical.

## Test/build signals
Build requires clocks, reset control, stmmac platform, and optional MIIC PCS support. Runtime validation should cover all compatibles, reset assert/deassert during init/exit, GBETH four-clock enablement, GMAC single-clock operation with PCS, and timestamp latency flag behavior.
