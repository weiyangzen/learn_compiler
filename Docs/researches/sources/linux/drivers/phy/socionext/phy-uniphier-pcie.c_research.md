# Research: sources/linux/drivers/phy/socionext/phy-uniphier-pcie.c

## Purpose
This file implements the UniPhier PCIe PHY driver. It configures legacy and newer PCIe PHY blocks, writes analog parameters through the PHY TESTI/TESTO interface, and optionally switches shared system glue into PCIe mode.

## Important APIs/Data Structures
`struct uniphier_pciephy_priv` holds MMIO, device, clocks, resets, and SoC data. `struct uniphier_pciephy_soc_data` records whether the hardware is legacy, whether two PHY lanes must be programmed, and an optional `set_phymode()` syscon callback. `uniphier_pciephy_set_param()` abstracts the indirect TESTI/TESTO register update protocol.

## Control Flow
Probe maps resources, gets legacy or non-legacy clock/reset names, creates the PHY, optionally looks up `socionext,syscon`, and runs the mode-select callback. Init enables clocks, deasserts resets, forces one-port selection, and for non-legacy hardware writes RX EQ, VCO, and clamp parameters for one or two PHYs before deasserting PHY reset. Exit asserts reset and disables clocks.

## Dependencies
The driver depends on clk, reset, platform MMIO, regmap/syscon, OF match data, generic PHY, and bitfield helpers.

## Integration Points
The OF match table supports Pro5, LD20, PXs3, and NX1. LD20 sets `SG_USBPCIESEL` to PCIe mode; NX1 sets `SC_US3SRCSEL` for two-lane source selection. Consumers use the simple PHY xlate path.

## Risks
The indirect TESTI/TESTO sequence requires dummy reads and write-enable toggling; small ordering changes can corrupt analog programming. Legacy and non-legacy resource names differ. Syscon mode setup is skipped if the phandle lookup fails, so boards relying on mode switching need correct DT.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_UNIPHIER_PCIE`. Useful runtime signals are successful clock/reset acquisition, no provider registration failure, and PCIe link training after `.init` applies the PHY parameters.
