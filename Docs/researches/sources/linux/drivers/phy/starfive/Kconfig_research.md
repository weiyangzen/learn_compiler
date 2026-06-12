# Research: sources/linux/drivers/phy/starfive/Kconfig

## Purpose
This Kconfig file exposes StarFive JH7110 PHY drivers for MIPI D-PHY RX/TX, PCIe/USB3 PHY, and USB2 PHY.

## Important APIs/Data Structures
The symbols are `PHY_STARFIVE_JH7110_DPHY_RX`, `PHY_STARFIVE_JH7110_DPHY_TX`, `PHY_STARFIVE_JH7110_PCIE`, and `PHY_STARFIVE_JH7110_USB`. They are under `ARCH_STARFIVE || COMPILE_TEST`, select `GENERIC_PHY`, and the D-PHY options also select `GENERIC_PHY_MIPI_DPHY`.

## Control Flow
There is no runtime flow. The selected symbols drive adjacent Makefile object inclusion for the four JH7110 PHY drivers.

## Dependencies
The D-PHY and PCIe options depend on `HAS_IOMEM`; USB2 depends on `USB_SUPPORT`. All require the generic PHY framework.

## Integration Points
These options enable PHY providers used by StarFive camera/display MIPI controllers, PCIe or USB3 controller glue, and USB2/Cadence USB controller integration.

## Risks
The D-PHY options rely on generic MIPI D-PHY helpers; disabling them removes configure/validate support expected by display/camera stacks. The PCIe option description notes USB3 reuse, so one option controls two possible protocols.

## Test/Build Signals
Expected objects are `phy-jh7110-dphy-rx.o`, `phy-jh7110-dphy-tx.o`, `phy-jh7110-pcie.o`, and `phy-jh7110-usb.o` when their symbols are enabled.
