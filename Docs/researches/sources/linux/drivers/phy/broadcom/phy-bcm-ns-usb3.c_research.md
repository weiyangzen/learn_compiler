# Research: sources/linux/drivers/phy/broadcom/phy-bcm-ns-usb3.c

## Purpose
This MDIO driver initializes Broadcom Northstar USB3 PHYs for AX and BX families. It programs PHY register blocks over MDIO and deasserts USB3 system reset through a DMP syscon resource.

## Important APIs/Data Structures
`enum bcm_ns_family` distinguishes AX and BX initialization sequences. `struct bcm_ns_usb3` stores device, family, DMP MMIO base, MDIO device, and PHY handle. PHY ops implement `.init`; MDIO probe creates the generic PHY.

## Control Flow
MDIO probe allocates state, reads match data, resolves `usb3-dmp-syscon` to a resource, maps it, creates a PHY, and registers `of_phy_simple_xlate`. Init asserts USB3 system reset, then runs family-specific MDIO writes. BX programs PLL30, PLLA, PIPE LFPS/deglitch, TX PMD SSC, and deasserts reset. AX writes PLL30 and other vendor values, enables SSC, and deasserts reset.

## Dependencies
The driver depends on MDIO/PHYLIB infrastructure, generic PHY, OF address translation, BCMA reset register definitions, and polling/delay headers.

## Integration Points
Compatible strings are `brcm,ns-ax-usb3-phy` and `brcm,ns-bx-usb3-phy`. The PHY is registered from an MDIO device rather than a platform device, and consumers use generic PHY phandles.

## Risks
Most initialization values are SDK-derived magic constants. MDIO write failures abort only where return values are checked; some sequence writes ignore individual errors. Wrong family match data can apply the wrong register sequence.

## Test/Build Signals
Build requires `PHYLIB`. Runtime signals include successful MDIO probe, USB3 DMP mapping, no MDIO write errors in checked paths, and SuperSpeed link bring-up.
