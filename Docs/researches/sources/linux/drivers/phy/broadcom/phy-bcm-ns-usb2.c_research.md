# Research: sources/linux/drivers/phy/broadcom/phy-bcm-ns-usb2.c

## Purpose
This driver initializes the Broadcom Northstar USB2 PHY PLL based on the reference clock rate. It writes USB2 PLL divider settings through the DMU control register and a syscon lock/unlock register.

## Important APIs/Data Structures
`struct bcm_ns_usb2` stores device, reference clock, PHY handle, `clkset` syscon regmap, and base MMIO pointer. The only PHY op is `.init`.

## Control Flow
Probe maps the control register, looks up `brcm,syscon-clkset`, gets the `phy-ref-clk`, creates the PHY, and registers `of_phy_simple_xlate`. Init enables the reference clock, reads its rate, reads the current USB2 control value, derives `pdiv` from existing bits or defaults to 8, computes `ndiv` for a 1920 MHz target, unlocks PLL settings with `0x0000ea68`, writes the new ndiv, locks settings again, and disables the reference clock.

## Dependencies
The driver depends on generic PHY, clocks, MFD syscon/regmap, BCMA DMU bit definitions, OF platform support, and MMIO access.

## Integration Points
The compatible string is `brcm,ns-usb2-phy`. The device tree must provide a `brcm,syscon-clkset` phandle and a `phy-ref-clk` clock.

## Risks
A zero reference clock rate fails init. The magic syscon unlock value and computed divider must match hardware expectations. The reference clock is enabled only temporarily, so other hardware must maintain needed clocks after PLL programming.

## Test/Build Signals
Runtime signals include successful syscon lookup, nonzero reference clock, USB2 PLL programming, and USB2 controller enumeration on Northstar systems.
