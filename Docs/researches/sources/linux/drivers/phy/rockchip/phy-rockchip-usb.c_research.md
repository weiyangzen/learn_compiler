# Research: sources/linux/drivers/phy/rockchip/phy-rockchip-usb.c

## Purpose
This file implements the legacy Rockchip USB 2.0 PHY provider for RK3066A, RK3188, and RK3288. It exposes each child PHY as a generic PHY and, when the `rockchip.usb_uart` early parameter is used in a built-in kernel, can repurpose one USB PHY as a UART bypass path.

## Important APIs and Data Structures
Key structures are `rockchip_usb_phy_base`, `rockchip_usb_phy`, `rockchip_usb_phy_pdata`, and per-SoC `rockchip_usb_phys` arrays. Generic PHY operations are `rockchip_usb_phy_power_on()`, `rockchip_usb_phy_power_off()`, and `rockchip_usb_phy_reset()`. The file also registers a synthetic 480 MHz clock using `rockchip_usb_phy480m_ops`, whose enable path clears `SIDDQ` and whose disable path powers the analog PHY down.

## Control Flow
`rockchip_usb_phy_probe()` obtains SoC match data, resolves the GRF regmap from the parent syscon or `rockchip,grf`, then iterates available child nodes. `rockchip_usb_phy_init()` reads each child `reg`, matches it to the SoC PHY table, optionally registers a 480 MHz clock provider, creates the generic PHY, gets optional `vbus`, and leaves the PHY powered down unless USB-UART mode claims it. Power-on enables optional VBUS and the 480 MHz clock; power-off disables the clock and VBUS through the clock disable callback. Reset toggles an optional `phy-reset`.

## Dependencies
The driver depends on OF child nodes, regmap/syscon access to GRF registers, the generic PHY framework, common clock APIs, optional reset controls, and optional regulator supplies. USB-UART support depends on early boot OF matching and writable GRF fields.

## Integration Points
Device tree compatibles select RK3066A/RK3188/RK3288 pdata. Child PHY nodes consume the generated 480 MHz clock through the OF clock provider and the PHY through `of_phy_simple_xlate`. The early parameter path configures GRF bypass bits before normal driver probe.

## Risks
USB-UART mode makes the selected PHY unavailable to normal PHY power operations and returns `-EBUSY`. GRF write-mask values must match SoC register layouts. Missing child `reg` values, wrong PLL names, or absent GRF phandles prevent probe. Regulator disable is tied to clock disable, so clock lifetime and PHY power lifetime must remain aligned.

## Test and Build Signals
Build coverage comes from compiling the Rockchip PHY driver with OF, COMMON_CLK, REGMAP, RESET, and GENERIC_PHY support. Runtime signals are successful probe, child clock provider registration, clean regulator enable/disable paths, and functional USB or UART bypass on matching RK SoCs.
