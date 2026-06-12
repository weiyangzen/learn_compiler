# Research: sources/linux/drivers/phy/phy-lpc18xx-usb-otg.c

## Purpose
This file provides a generic PHY driver for the internal USB OTG PHY on NXP LPC18xx/43xx SoCs. It configures a 480 MHz PHY clock and controls an enable bit in the parent CREG syscon.

## Important APIs/Data Structures
`struct lpc18xx_usb_otg_phy` contains the generic `struct phy`, clock, and CREG regmap. PHY ops are init, exit, power_on, and power_off. The important register field is `LPC18XX_CREG_CREG0_USB0PHY`, where clearing the bit enables the PHY and setting it powers it off.

## Control Flow
Probe obtains the parent syscon regmap, gets the unnamed clock, creates a PHY with `lpc18xx_usb_otg_phy_ops`, stores driver data, and registers a simple OF provider. Init sets the clock rate to 480 MHz and prepares it. Power-on enables the clock and clears the CREG disable bit, rolling back the clock if regmap update fails. Power-off sets the disable bit and then disables the clock. Exit unprepares the clock.

## Dependencies
The driver depends on common clock APIs, regmap/syscon, OF, platform devices, and generic PHY provider helpers.

## Integration Points
Device-tree nodes with compatible `nxp,lpc1850-usb-otg-phy` expose this PHY through `of_phy_simple_xlate`. USB controller consumers call the generic PHY lifecycle APIs.

## Risks
The syscon is assumed to be the parent OF node. Clock rate setting is required and failure prevents init. Power-off returns immediately on regmap failure and leaves the clock enabled, which is appropriate for consistency but important for callers to handle.

## Test/Build Signals
Build signal is successful compilation with clk, syscon, and generic PHY support. Runtime signal is a registered PHY provider and successful 480 MHz clock prepare/enable plus CREG bit transitions during power cycles.
