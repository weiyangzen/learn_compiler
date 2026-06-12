# Research: sources/linux/drivers/phy/broadcom/phy-bcm63xx-usbh.c

## Purpose
This driver supports BCM63xx USBH PHY controller variants. It abstracts different register layouts and per-SoC power/setup quirks while exposing one generic PHY.

## Important APIs/Data Structures
`enum usbh_regs` names logical USBH registers, and `struct bcm63xx_usbh_phy_variant` maps each logical register to an offset plus variant-specific set/clear masks. Variant tables cover BCM6318, BCM6328, BCM6358, BCM6368/6362, and BCM63268. `struct bcm63xx_usbh_phy` stores base, optional clocks, reset, selected variant, and device-mode flag. PHY ops implement init, exit, power_on, and power_off, with a custom xlate that stores device-mode state from phandle arg 0.

## Control Flow
Probe reads match data, maps the register resource, gets the exclusive reset and optional clocks, creates the PHY, stores drvdata, and registers the custom provider. Xlate records whether the consumer requested device mode. Init enables clocks, resets the device, configures endian/data swap, setup bits, USB simulation bits, optional test-port magic value, and optional UTMI device-mode bit. Power-on and power-off update PLL control bits using variant masks. Exit disables the optional clocks.

## Dependencies
The driver depends on generic PHY, clocks, reset controls, platform MMIO, OF match data, and raw MMIO access. It uses optional clocks named `usbh` and `usb_ref`.

## Integration Points
Compatible strings include `brcm,bcm6318-usbh-phy`, `brcm,bcm6328-usbh-phy`, `brcm,bcm6358-usbh-phy`, `brcm,bcm6362-usbh-phy`, `brcm,bcm6368-usbh-phy`, and `brcm,bcm63268-usbh-phy`. USB host/device controller nodes pass a mode argument to the PHY phandle.

## Risks
Variant register maps use `-1` for unavailable registers, so all accesses must remain guarded by `usbh_has_reg()`. The phandle xlate mutates shared `device_mode`; multiple consumers with different mode arguments could conflict. Some values are vendor-derived magic settings, especially the BCM6358 test-port value.

## Test/Build Signals
Runtime signals include successful reset/clock enable, correct variant match, USB host/device operation per phandle argument, and correct PLL power state on suspend/resume.
