# Research: sources/linux/drivers/usb/phy/phy-keystone.c

## Purpose
This file implements the TI Keystone USB PHY wrapper used with DWC3 controllers. It reuses the generic NOP PHY framework and adds Keystone-specific reference clock enable/disable in PHY control registers.

## Important APIs/Data Structures
`struct keystone_usbphy` embeds `struct usb_phy_generic` and stores the mapped PHY control base. Important callbacks are `keystone_usbphy_init()` and `keystone_usbphy_shutdown()`, which toggle `PHY_REF_SSP_EN` in `USB_PHY_CTL_CLOCK`.

## Control Flow
Probe maps the MMIO resource, creates a generic PHY object, overrides init/shutdown callbacks, stores driver data, and registers the PHY. Init sets the reference clock enable bit. Shutdown clears it. Remove unregisters the PHY.

## Dependencies
It depends on platform MMIO resources, OF matching, the generic NOP PHY helper, and legacy USB PHY registration.

## Integration Points
It matches `ti,keystone-usbphy` and registers a USB2 PHY that can be consumed by the Keystone USB controller stack. Kconfig requires `NOP_USB_XCEIV`, so generic helper code is available.

## Risks
The driver only controls one bit and relies on the generic helper for clocks/regulators/reset; platform descriptions must supply anything else needed. Register offsets must match Keystone hardware.

## Test/Build Signals
Build is controlled by `CONFIG_KEYSTONE_USB_PHY`. Runtime signals include resource mapping, PHY registration, and observed reference clock enable/disable during PHY init/shutdown.
