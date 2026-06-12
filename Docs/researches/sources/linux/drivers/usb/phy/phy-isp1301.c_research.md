# Research: sources/linux/drivers/usb/phy/phy-isp1301.c

## Purpose
This file implements an I2C driver for the NXP ISP1301 USB transceiver. It registers a legacy USB2 PHY and provides basic transceiver initialization plus VBUS drive control.

## Important APIs/Data Structures
`struct isp1301` contains `struct usb_phy`, a mutex, and the I2C client. Important helpers are `isp1301_write()`, `isp1301_clear()`, `isp1301_phy_init()`, `isp1301_phy_set_vbus()`, `isp1301_probe()`, and exported `isp1301_get_client()`.

## Control Flow
Probe allocates state, initializes the USB PHY callbacks, registers the PHY, and stores a global I2C client for non-DT users. PHY init disables UART mode, configures speed and bidirectional mode, sets pulldowns, clears pullups, and masks all interrupts. `set_vbus` sets or clears `OTG1_VBUS_DRV`. Remove unregisters the PHY and clears the global client.

## Dependencies
The driver depends on I2C SMBus byte writes, ISP1301 register definitions from `linux/usb/isp1301.h`, OF/I2C matching, and legacy USB PHY APIs.

## Integration Points
It matches I2C ID `isp1301` and OF compatible `nxp,isp1301`. Other code can call `isp1301_get_client()` with a DT node or rely on the single global non-DT client.

## Risks
Only one non-DT ISP1301 is supported due to the global client. Probe does not check the return from `usb_add_phy_dev()`. The mutex is initialized but local write helpers do not use it in this file.

## Test/Build Signals
Build is controlled by `CONFIG_USB_ISP1301` and I2C dependencies. Runtime signals include I2C probe, PHY registration, successful SMBus writes during init, and VBUS drive changes.
