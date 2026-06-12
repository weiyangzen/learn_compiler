# Research: sources/linux/drivers/usb/phy/phy-generic.c

## Purpose
This file implements the generic NOP USB transceiver driver for autonomous or controller-integrated PHYs. It provides a reusable `usb_phy_generic` setup helper plus a standalone `usb_phy_generic` platform driver.

## Important APIs/Data Structures
Exported APIs are `usb_phy_generic_register()`, `usb_phy_generic_unregister()`, `usb_gen_phy_init()`, `usb_gen_phy_shutdown()`, and `usb_phy_gen_create_phy()`. The driver operates on `struct usb_phy_generic` defined in `phy-generic.h` and uses `usb_otg` callbacks for host, peripheral, and optional VBUS regulator control.

## Control Flow
The helper creates a PHY object by reading optional clock frequency, reset GPIO, VBUS-detect GPIO, `main_clk`, `vcc` regulator, and exclusive `vbus` regulator. Probe allocates state, calls the helper, optionally requests a threaded VBUS GPIO IRQ, initializes the current OTG state, installs init/shutdown, registers the PHY, and marks wakeup capability from `wakeup-source`. Init enables `vcc`, prepares the clock, and toggles reset. Shutdown asserts reset, disables clock, and disables `vcc`.

## Dependencies
It depends on platform devices, generic device properties, GPIO descriptors, regulators, clocks, IRQs, USB gadget/OTG/PHY APIs, and the local header.

## Integration Points
It registers as `usb_phy_generic` and matches `usb-nop-xceiv`. Other drivers in this subset, such as AM335x and Keystone, call `usb_phy_gen_create_phy()` and then override init/shutdown behavior.

## Risks
Suspend/resume toggles clock and regulator based on wakeup policy, so wake-enabled systems keep power. VBUS GPIO notification assumes B-device behavior. `usb_phy_generic_unregister()` expects a valid platform device pointer from `usb_phy_generic_register()`.

## Test/Build Signals
Build is controlled by `CONFIG_NOP_USB_XCEIV`. Runtime signals include PHY registration, reset GPIO toggling, clock/regulator enable-disable, VBUS GPIO IRQ notifications, and consumers successfully obtaining the USB2 PHY.
