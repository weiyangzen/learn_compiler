# Research: sources/linux/drivers/phy/socionext/phy-uniphier-usb3ss.c

## Purpose
This file implements the SuperSpeed PHY side of UniPhier USB3 controllers. It programs SS analog parameters through a TESTI/TESTO access protocol and manages link, GIO, PHY, optional external clock, reset, and VBUS resources.

## Important APIs/Data Structures
`struct uniphier_u3ssphy_priv` stores MMIO, device, clocks, resets, regulator, and SoC data. `struct uniphier_u3ssphy_param` describes indirect bitfields to write. `struct uniphier_u3ssphy_soc_data` records legacy mode and up to seven parameter entries. `uniphier_u3ssphy_ops` exposes `.init`, `.exit`, `.power_on`, and `.power_off`.

## Control Flow
Probe acquires legacy or non-legacy resources, the common link resources, optional VBUS, creates the PHY, and registers the provider. Init enables parent clocks and resets; non-legacy paths iterate the SoC parameter table and write each field through the TESTI/TESTO sequence. Power-on enables `phy-ext`, `phy`, deasserts reset, and enables VBUS. Power-off and exit reverse these actions.

## Dependencies
The driver uses clk, reset, regulator, generic PHY, platform MMIO, and bitfield helpers. It is paired with `phy-uniphier-usb3hs.c` through the USB3 Kconfig option.

## Integration Points
OF compatibles map Pro4/Pro5 to legacy data, PXs2 to seven SS trim parameters, and LD20/PXs3/NX1 to a three-parameter table. Consumers use `of_phy_simple_xlate`.

## Risks
The TESTI/TESTO programming sequence depends on dummy reads and write-enable toggles, so register access ordering is critical. As with the HS driver, legacy mode changes resource names. Optional VBUS failures are ignored except for probe defer, which can hide supply-description mistakes.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_UNIPHIER_USB3`. Runtime signals include successful SS link operation, no clock/reset acquisition failures, and correct provider registration for USB3 controller consumers.
