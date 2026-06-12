# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-meson.c

## Purpose
This driver is the older Amlogic Meson6/Meson8 DWMAC glue layer. It provides a simple speed-dependent register bit update for 10/100 operation and otherwise relies on the generic stmmac core for MAC setup.

## Important APIs/data structures
`struct meson_dwmac` stores the device pointer and the mapped auxiliary register. `meson6_dwmac_set_clk_tx_rate()` reads the register, sets or clears `ETHMAC_SPEED_100` for 100 Mbps or 10 Mbps, and ignores other speeds.

## Control flow
`meson6_dwmac_probe()` gets stmmac resources, parses DT platform data, allocates `struct meson_dwmac`, maps resource index 1, stores it as `plat_dat->bsp_priv`, installs `set_clk_tx_rate`, and calls `stmmac_dvr_probe()`.

## Dependencies
The file depends on the second platform MMIO resource, stmmac DT parsing, Linux IO accessors, and the stmmac platform remove/PM helpers. The binding match is `amlogic,meson6-dwmac`.

## Integration points
The stmmac core calls `set_clk_tx_rate` during link speed changes, allowing this glue register to track 10/100 speed. Removal and PM use standard stmmac platform helpers.

## Risks
The callback does not validate unsupported speeds and leaves the register unchanged for values other than 10/100. Missing resource index 1 prevents probe. The file has no clock/reset handling, so platform DT and boot firmware must provide a ready hardware block.

## Test/build signals
Build needs stmmac platform and MMIO support. Runtime testing should verify probe with the auxiliary register resource and link changes between 10 and 100 Mbps. If 1000 Mbps is used on a board, behavior should be confirmed because this file does not explicitly program that case.
