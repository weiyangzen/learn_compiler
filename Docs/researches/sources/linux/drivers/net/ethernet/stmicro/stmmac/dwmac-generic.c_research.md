# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-generic.c

## Purpose
This file provides the generic DWMAC platform driver for standard Synopsys-compatible DT nodes and legacy platform-data users.

## Important APIs/Data Structures
The primary function is `dwmac_generic_probe`. It uses `struct stmmac_resources` and `struct plat_stmmacenet_data`, then calls `devm_stmmac_pltfr_probe`. The OF match table covers multiple `snps,dwmac-*`, `snps,dwxgmac*`, and `st,spear600-gmac` compatibles.

## Control Flow
Probe obtains common STMMAC platform resources. If the device has an OF node, it parses DT using `devm_stmmac_probe_config_dt`; otherwise it falls back to platform data and supplies default multicast hash and unicast filter counts. The resulting platform data and resources are handed to the common STMMAC platform probe.

## Dependencies
The file depends on platform devices, OF matching, the STMMAC core and platform helper layer, and common constants such as `HASH_TABLE_SIZE`.

## Integration Points
This is the catch-all glue for boards whose DWMAC integration needs no SoC-specific register programming. It is built by `CONFIG_DWMAC_GENERIC`.

## Risks
Generic binding is intentionally minimal; hardware requiring resets, clocks, syscon mode selection, delay tuning, or quirks must not rely on this driver alone. Non-OF platform-data paths need complete caller-provided `plat_stmmacenet_data` or probe fails.

## Test/Build Signals
Build with `CONFIG_DWMAC_GENERIC`. Runtime validation should cover DT probe for each generic compatible class, legacy platform-data probe, missing platform data rejection, and successful netdev registration through `devm_stmmac_pltfr_probe`.
