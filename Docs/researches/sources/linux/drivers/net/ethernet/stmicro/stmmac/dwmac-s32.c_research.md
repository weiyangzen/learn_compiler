# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-s32.c

## Purpose
This file is the NXP S32G/R GMAC glue layer. It configures interface clocks, selects the PHY interface control register, enables optional multi-IRQ mode when per-queue interrupts are present, sets S32-specific FIFO/core settings, and registers the GMAC4 instance with stmmac.

## Important APIs/data structures
`struct s32_priv_data` stores MAC MMIO, optional control/status MMIO, syscon regmap and offset, device, PHY interface pointer, and TX/RX clocks. Main helpers are `s32_gmac_write_phy_intf_select()`, `s32_gmac_init()`, `s32_gmac_exit()`, `s32_gmac_setup_multi_irq()`, and `s32_dwmac_probe()`.

## Control flow
Probe allocates private state, gets stmmac resources, parses DT, resolves `nxp,phy-sel` syscon or maps resource 1 as fallback, gets `tx` and `rx` clocks, sets GMAC4/PMT/SPH/FIFO parameters, detects per-queue IRQ availability, installs init/exit and TX clock-rate callbacks, and calls `stmmac_pltfr_probe()`. Init enables TX/RX clocks, sets both to 125 MHz, and writes the PHY selection value.

## Dependencies
Dependencies include `tx` and `rx` clocks, either `nxp,phy-sel` syscon or a second MMIO resource, stmmac platform helpers, and optional per-queue IRQ resources. Binding match is `nxp,s32g2-dwmac`.

## Integration points
Stmmac sees GMAC4 core type, PMT enabled, SPH disabled, 20 KiB FIFO sizes, `clk_tx_i`, `set_clk_tx_rate = stmmac_set_clk_tx_rate`, optional `STMMAC_FLAG_MULTI_MSI_EN`, and lifecycle callbacks through `init` and `exit`.

## Risks
`s32_gmac_write_phy_intf_select()` currently writes the RGMII selector regardless of `plat->phy_interface`, so non-RGMII modes are not truly selected despite stored interface mode. Multi-IRQ mode is all-or-nothing based on every TX/RX queue IRQ being present. Clock enable failure paths must keep TX/RX clocks balanced.

## Test/build signals
Build requires clock, syscon/regmap, platform IRQ, and stmmac platform support. Runtime validation should cover syscon and MMIO fallback selection, missing queue IRQ fallback to MAC IRQ mode, 125 MHz clock programming, GMAC4 core detection, and link operation with the expected RGMII interface.
