# Research: sources/linux/drivers/phy/socionext/phy-uniphier-ahci.c

## Purpose
This file implements the UniPhier AHCI/SATA PHY driver for Pro4, PXs2, and PXs3 SoCs. It manages controller/link clocks and resets, programs generation-specific PHY parameters, and exports one generic PHY for AHCI controller consumers.

## Important APIs/Data Structures
`struct uniphier_ahciphy_priv` stores the device, MMIO base, parent and PHY clocks/resets, legacy resets, and SoC data. `struct uniphier_ahciphy_soc_data` supplies optional `init`, `power_on`, and `power_off` callbacks plus flags for legacy layout, ready-bit polarity, and dedicated PHY clock. `uniphier_ahciphy_ops` provides `.init`, `.exit`, `.power_on`, and `.power_off`.

## Control Flow
Probe matches SoC data, maps the register window, gets the required link clock/reset, optional PHY clock, PHY reset, and legacy GIO/PM/TX/RX resources. Init enables parent clocks, deasserts parent resets, then runs SoC register programming. Power-on enables the PHY clock, deasserts the PHY reset, and runs SoC-specific PLL/clock/reset sequencing. Power-off and exit unwind those resources.

## Dependencies
The driver uses clk, reset, generic PHY, platform MMIO, `readl_poll_timeout`, and bitfield helpers. It depends on device tree clock/reset names matching the selected SoC data.

## Integration Points
OF compatibles select `uniphier_pro4_data`, `uniphier_pxs2_data`, or `uniphier_pxs3_data`. The AHCI controller consumes this provider through `of_phy_simple_xlate`.

## Risks
The Pro4 legacy path has multi-reset error unwinds and RX-ready polling; ordering mistakes can leave TX/PM resets deasserted or clocks enabled. PXs2/PXs3 differ in PLL ready polarity, so using the wrong compatible can invert success detection. PXs3 initialization includes dummy reads as stabilization delay, making timing sensitive to register behavior.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_UNIPHIER_AHCI`. Runtime signals include successful mapping and resource acquisition, no PLL-ready timeout messages, and balanced init/exit and power-on/off calls from the AHCI controller.
