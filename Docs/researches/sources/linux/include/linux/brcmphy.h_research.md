# Research: sources/linux/include/linux/brcmphy.h

## Purpose
Defines Broadcom Ethernet PHY identifiers, feature flags, register addresses, shadow register selectors, and bit masks used by PHY drivers that configure BCM54xx, BCM7xxx, BroadR-Reach/LRE, Wake-on-LAN, EEE, LED, and cable diagnostic features.

## Important APIs/Data Structures
This header is macro-only. Important groups include `PHY_ID_BCM*`, `PHY_BCM_OUI_*`, `PHY_BRCM_*` flags, `MII_BCM54XX_*` register constants, `BCM54XX_SHD_*` shadow selectors, LRE `LRE*` masks, WOL `BCM54XX_WOL_*` registers, and enhanced cable diagnostic result masks.

## Control Flow
There is no executable control flow. Consumers combine selector and bit macros to issue MDIO register reads and writes in a device-specific sequence.

## Dependencies
Includes `linux/phy.h` and relies on common bit macros such as `BIT()` and `GENMASK()` made available through kernel headers.

## Integration Points
Integrates with Broadcom PHY and switch drivers, phylib, MDIO accessors, Wake-on-LAN setup, LED configuration, auto-power-down handling, and diagnostic code.

## Risks
Incorrect register constants can misconfigure hardware, especially shadow register writes where selector and data bits share a register. Some expansion selectors intentionally alias, so consumers must use the correct access path.

## Test/Build Signals
Compilation validates macro availability. Runtime signals come from PHY probing, link negotiation, WOL behavior, LED modes, and cable diagnostic results on supported Broadcom devices.
