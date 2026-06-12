# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-meson8b.c

## Purpose
This file is the Amlogic Meson8b/Meson8m2/GXBB/AXG/G12A DWMAC glue layer. It builds and controls an internal RGMII TX clock tree, programs PRG_ETH registers for RGMII/RMII mode, applies TX/RX internal delay settings, and then registers the MAC with stmmac.

## Important APIs/data structures
`struct meson8b_dwmac_data` supplies the per-compatible mode setter and whether PRG_ETH1 RX delay exists. `struct meson8b_dwmac` stores mapped registers, PHY mode, delay values, timing adjustment clock, and generated RGMII TX clock. `struct meson8b_dwmac_clk_configs` holds mux/divider/fixed-factor/gate clock hardware used by `meson8b_init_rgmii_tx_clk()`.

## Control flow
Probe parses stmmac resources and DT data, allocates private state, maps resource index 1, reads delay properties, validates delay ranges, gets optional `timing-adjustment`, programs RGMII delays, registers the generated TX clock, sets the PHY mode through variant data, initializes PRG_ETH clock behavior, stores `bsp_priv`, and calls `stmmac_dvr_probe()`.

## Dependencies
Dependencies include platform MMIO resource 1, clock provider APIs, optional `timing-adjustment` clock, Amlogic delay properties (`amlogic,tx-delay-ns`, legacy `amlogic,rx-delay-ns`, and generic `rx-internal-delay-ps`), and stmmac platform helpers. Supported compatibles map to Meson8b/GXBB, AXG, and G12A variant data.

## Integration points
The driver exposes the generated `rgmii_tx_clk` to local clock APIs and preconfigures PHY mode before stmmac core registration. Standard stmmac PM/remove is used after probe. The shared stmmac DT parser supplies the interface mode that drives all register decisions.

## Risks
Delay constraints differ by variant: older PRG_ETH0 logic accepts only 0 or 2000 ps RX delay, while G12A accepts 0..3000 ps in 200 ps steps. RX retiming at 2000 ps requires a timing-adjustment clock. Clock registration uses device-name-derived clock names, so probe ordering and clock parent availability matter.

## Test/build signals
Build requires common clock framework, clk providers, OF, and stmmac platform support. Runtime validation should cover RGMII, RGMII_ID/RXID/TXID, RMII, delay validation errors, generated 125 MHz RGMII TX clock enablement, and all compatible-specific mode setters.
