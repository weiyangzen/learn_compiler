# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-rzn1.c

## Purpose
This file adds Renesas RZ/N1-specific PCS support around an otherwise standard stmmac platform device. It creates a MIIC phylink PCS from `pcs-handle` and exposes it to the stmmac/phylink path.

## Important APIs/data structures
The core callbacks are `rzn1_dwmac_pcs_init()`, `rzn1_dwmac_pcs_exit()`, and `rzn1_dwmac_select_pcs()`. They operate on `struct stmmac_priv` and store the created PCS in `priv->hw->phylink_pcs`. Probe uses `plat_stmmacenet_data` as its own `bsp_priv`.

## Control flow
`rzn1_dwmac_probe()` gets platform resources, parses stmmac DT configuration, installs PCS callbacks, and calls `stmmac_dvr_probe()`. PCS initialization later parses the `pcs-handle` phandle, creates a MIIC PCS with `miic_create()`, drops the OF node reference, and stores the PCS pointer. Exit destroys it if present.

## Dependencies
Dependencies are stmmac platform helpers, OF phandle parsing, phylink PCS infrastructure, and `pcs-rzn1-miic`. Binding match is `renesas,rzn1-gmac`.

## Integration points
The integration point is phylink PCS selection through stmmac callbacks. The MAC datapath, resources, and PM behavior otherwise come from the generic stmmac platform path.

## Risks
If `pcs-handle` is missing, probe still succeeds and no PCS is selected. If `miic_create()` fails, stmmac initialization fails through the PCS init callback. The select callback always returns the stored PCS regardless of interface, so binding and phylink configuration must ensure the PCS is appropriate.

## Test/build signals
Build requires MIIC PCS and stmmac platform support. Runtime validation should test with and without `pcs-handle`, verify PCS destruction on remove, and confirm phylink uses the MIIC PCS for the intended interface.
