# Research: sources/linux/drivers/phy/spacemit/phy-k1-pcie.c

## Purpose
This driver supports the SpacemiT K1 PCIe PHYs and the port-A PCIe/USB3 combo PHY. It configures operating mode, performs one-time combo-PHY termination calibration, registers an internal PHY PLL clock, and exports generic PHY providers for PCIe-only and combo ports.

## Important APIs/Data Structures
`struct k1_pcie_phy` stores the provider device, PHY, MMIO, lane count, private PLL clock, combo type, and PMU regmap. Static `k1_phy_rterm` caches calibrated RX/TX termination values for all PCIe PHYs. `k1_pcie_phy_ops` exposes `.init` and `.exit`; combo xlate validates a one-cell `PHY_TYPE_PCIE` or `PHY_TYPE_USB3` argument.

## Control Flow
Probe identifies combo versus PCIe-only by match data. PCIe-only ports defer until port A has produced valid calibration values. All ports map registers, deassert the PHY reset, derive lane count, create a PHY, register a private PLL clock, and register the provider. Combo probe also gets the APMU syscon and performs calibration by temporarily selecting PCIe mode, enabling PCIe app clocks/resets, polling `R_TUNE_DONE`, and caching termination fields. Init selects USB3 or PCIe mode, programs termination and PLL-related registers, then enables the private PLL clock.

## Dependencies
The driver uses clk provider APIs, reset bulk APIs, regmap/syscon, platform MMIO, generic PHY, `dt-bindings/phy/phy.h`, and polling helpers.

## Integration Points
OF compatibles are `spacemit,k1-combo-phy` and `spacemit,k1-pcie-phy`. The combo PHY uses the `spacemit,apmu` syscon to switch PCIe/USB3 mode and clear `PCIE_APP_HOLD_PHY_RST`. Controller drivers consume the PHY and are expected to manage their own application clocks/resets during normal operation.

## Risks
Global calibration state means port A must probe before ports B/C; repeated probe deferrals are expected if ordering is wrong. `k1_combo_phy_sel()` uses a compact negated comparison that is easy to misread and should be handled carefully in maintenance. Calibration temporarily manipulates controller clocks/resets and mode selection, so failures can affect both PCIe and USB3 users.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_SPACEMIT_K1_PCIE`. Runtime signals include successful port-A calibration, valid PLL lock polling, no `-EPROBE_DEFER` loop for PCIe-only ports, and working PCIe or USB3 link depending on the combo PHY phandle argument.
