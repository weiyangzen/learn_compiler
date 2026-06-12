# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac-spacemit.c

## Purpose
This file is the Spacemit K3 DWMAC glue driver. It configures APMU syscon bits for PHY interface selection, Wake IRQ enablement, and RGMII TX/RX delay-line codes before registering the MAC with stmmac.

## Important APIs/data structures
`struct spacmit_dwmac` stores the APMU regmap and two offsets parsed from `spacemit,apmu`. Delay helpers are `spacemit_dwmac_detected_delay_value()`, `spacemit_dwmac_set_delay()`, and `spacemit_dwmac_fix_delay()`. Interface exposure and selection are implemented by `spacemit_get_interfaces()` and `spacemit_set_phy_intf_sel()`.

## Control flow
Probe gets stmmac resources, allocates private state, parses generic stmmac DT data, enables the `tx` clock, looks up APMU regmap and offsets, enables or disables wake IRQ bits based on `stmmac_res.wol_irq`, reads optional TX/RX internal delay properties, installs interface callbacks and private state, programs delay lines, and calls `stmmac_dvr_probe()`.

## Dependencies
Dependencies include a `tx` clock, `spacemit,apmu` syscon phandle with two offset arguments, optional WoL IRQ resource, generic `tx-internal-delay-ps` and `rx-internal-delay-ps`, and stmmac platform helpers. Binding match is `spacemit,k3-dwmac`.

## Integration points
Stmmac calls `get_interfaces` to learn MII/RMII/RGMII support and `set_phy_intf_sel` to program APMU control bits. The wake IRQ resource discovered by stmmac resource parsing is reflected into APMU configuration.

## Risks
The struct name is misspelled `spacmit_dwmac`, which is harmless but easy to propagate. Delay conversion has a maximum accepted delay of 2800 ps and uses a K3-specific 0.9 factor formula; wrong board delay values fail probe. RMII is represented by clearing both MII and RGMII bits. `CTRL_PHY_IRQ_EN` is defined but unused.

## Test/build signals
Build requires clock, syscon/regmap, OF, math helpers, and stmmac platform support. Runtime validation should cover MII/RMII/RGMII selection, zero and nonzero delay values up to 2800 ps, invalid delay rejection, wake IRQ enable behavior, and link-speed operation.
