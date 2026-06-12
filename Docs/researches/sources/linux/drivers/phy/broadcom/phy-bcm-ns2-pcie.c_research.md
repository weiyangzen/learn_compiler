# Research: sources/linux/drivers/phy/broadcom/phy-bcm-ns2-pcie.c

## Purpose
This MDIO driver initializes the Broadcom Northstar2 PCIe PHY by selecting a PLL AFE block and setting the 100 MHz reference clock amplitude.

## Important APIs/Data Structures
The driver stores the `mdio_device` as PHY driver data. The PHY ops implement only `.init`. Constants include `BLK_ADDR_REG_OFFSET`, `PLL_AFE1_100MHZ_BLK`, `PLL_CLK_AMP_OFFSET`, and `PLL_CLK_AMP_2P05V`.

## Control Flow
MDIO probe creates a generic PHY bound to the MDIO node, stores the MDIO device as drvdata, and registers `of_phy_simple_xlate`. Init writes the block address register to select the 100 MHz PLL AFE page, then writes the amplitude value. Errors are logged and returned.

## Dependencies
The file depends on MDIO, OF MDIO matching, generic PHY, and module infrastructure.

## Integration Points
The compatible string is `brcm,ns2-pcie-phy`. PCIe host controllers consume this PHY through the generic PHY provider registered on the PHY device node.

## Risks
The initialization is minimal and assumes the selected block/page protocol is already valid for the MDIO device. Any MDIO write failure prevents PCIe PHY init. The module alias says `platform:phy-bcm-ns2-pci` even though the driver is an MDIO driver.

## Test/Build Signals
Runtime signals include successful MDIO probe, both MDIO writes returning zero, and PCIe link stability with the programmed 2.05 V reference clock amplitude.
