# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.c

## Purpose

This file implements the integrated PCS support used by STMMAC MAC variants that expose SGMII, 1000BASE-X, or 2500BASE-X-style in-band link state. It adapts MAC PCS registers to Linux phylink's `phylink_pcs` operations.

## Important APIs/data structures

The central object is `struct stmmac_pcs`, converted from `struct phylink_pcs` with `phylink_pcs_to_stmmac_pcs()`. Register offsets include `GMAC_AN_STATUS`, `GMAC_ANE_ADV`, `GMAC_ANE_LPA`, and `GMAC_TBI`; RGSMII status bits describe link, duplex, and speed.

The `dwmac_integrated_pcs_ops` table provides `.pcs_inband_caps`, `.pcs_enable`, `.pcs_disable`, `.pcs_get_state`, `.pcs_config`, and `.pcs_an_restart`.

## Control flow

`stmmac_integrated_pcs_init()` allocates the PCS object, derives PCS/RGSMII register addresses from `priv->ioaddr` and `stmmac_pcs_info`, installs phylink ops, detects TBI/RTBI support through `BMSR_ESTATEN`, advertises supported interfaces, and stores the PCS on `priv->integrated_pcs`.

When phylink enables the PCS, `dwmac_integrated_pcs_enable()` unmasks MAC PCS interrupts; disable masks them. State reads use Clause 22-style decode for 802.3z modes, or RGSMII status fields for SGMII/RGMII-like status. Configuration writes BASE-X advertisement when TBI/RTBI is present and controls AN with `dwmac_ctrl_ane()`.

## Dependencies

The file depends on `stmmac.h`, `stmmac_pcs.h`, phylink helpers, MII status bits, register I/O, and STMMAC MAC IRQ helpers. It also relies on `priv->hw->reverse_sgmii_enable` and platform flags such as `STMMAC_FLAG_SERDES_SUPPORTS_2500M`.

## Integration points

Phylink calls the PCS operations after the STMMAC core returns this PCS for a supported interface. MAC interrupt code calls `stmmac_integrated_pcs_irq()` to count PCS AN/link events, log state changes, and notify phylink through `phylink_pcs_change()`. `stmmac_integrated_pcs_get_phy_intf_sel()` maps phylink interfaces to STMMAC PHY interface select values.

## Risks

BASE-X autonegotiation is only enabled when extended status indicates TBI/RTBI support; otherwise BASE-X is treated as SGMII without AN. Incorrect `rgsmii_status_mask` or offsets in `stmmac_pcs_info` would produce wrong link state. Interrupt enabling depends on `int_mask`, so platform data must match the MAC interrupt layout.

## Test/build signals

Build requires phylink and STMMAC PCS declarations. Runtime validation includes successful PCS init, phylink reporting correct link transitions, PCS AN completion/link logs, and correct speed/duplex decode for in-band SGMII or 802.3z modes.
