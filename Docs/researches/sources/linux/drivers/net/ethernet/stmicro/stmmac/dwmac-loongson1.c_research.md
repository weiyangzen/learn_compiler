# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson1.c

## Purpose
This file is the platform glue layer for Loongson-1B and Loongson-1C DWMAC/EMAC instances. It configures Loongson syscon bits for MAC selection, PHY interface mode, shared pin usage, and shutdown release before handing the device to the generic stmmac platform probe.

## Important APIs/data structures
`struct ls1x_dwmac` stores stmmac platform data, syscon regmap, and MAC id. `struct ls1x_data` supplies per-compatible `setup` and `init` callbacks. Loongson-1B uses `ls1b_dwmac_setup()` to infer MAC id from the MMIO base and `ls1b_dwmac_syscon_init()` to configure GMAC0/GMAC1. Loongson-1C uses `ls1c_dwmac_syscon_init()` and `stmmac_get_phy_intf_sel()`.

## Control flow
`ls1x_dwmac_probe()` gets stmmac platform resources, resolves the `loongson,ls1-syscon` regmap, gets match data, allocates private state, parses stmmac DT configuration, attaches the selected init callback, runs optional setup, and calls `devm_stmmac_pltfr_probe()`. During stmmac initialization, the Loongson init callback programs syscon fields according to the selected PHY interface and deasserts MAC shutdown bits.

## Dependencies
The driver depends on DT platform resources, `loongson,ls1-syscon`, Linux regmap/syscon, and stmmac platform helpers. It supports `loongson,ls1b-gmac` and `loongson,ls1c-emac`.

## Integration points
Integration is via `plat_dat->bsp_priv` and `plat_dat->init`; the generic platform driver controls resource mapping and core registration. For LS1B, the MMIO base must match known GMAC0 or GMAC1 addresses so the correct syscon bits are changed.

## Risks
LS1B id detection is hard-coded to physical base addresses, so DT resource mistakes fail probe or configure the wrong register set. Supported modes are narrow: LS1B accepts `RGMII_ID` and `MII`; LS1C accepts GMII/MII or RMII selectors. Incorrect pinmux/syscon configuration can conflict with UART/PWM functions on GMAC1.

## Test/build signals
Build requires syscon/regmap and stmmac platform support. Runtime signals include "Unable to find syscon", invalid base address, and unsupported PHY mode errors. Validation should boot both LS1B MAC instances and LS1C in supported PHY modes and confirm syscon shutdown bits release the MAC.
