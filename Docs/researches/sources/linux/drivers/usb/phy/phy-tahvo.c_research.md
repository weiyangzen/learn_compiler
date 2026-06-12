# Research: sources/linux/drivers/usb/phy/phy-tahvo.c

## Purpose
This file implements the Tahvo USB transceiver driver for Retu/Tahvo MFD systems such as Nokia 770. It manages host/peripheral mode, VBUS state, extcon reporting, sysfs mode selection, and legacy USB PHY callbacks.

## Important APIs/Data Structures
`struct tahvo_usb` stores the platform device, `usb_phy`, cached VBUS state, serialization mutex, interface clock, IRQ, selected Tahvo mode, and extcon device. Key functions include `check_vbus_state()`, `tahvo_usb_become_host()`, `tahvo_usb_become_peripheral()`, `tahvo_usb_power_off()`, `tahvo_usb_set_host()`, `tahvo_usb_set_peripheral()`, and `otg_mode_store()`.

## Control Flow
Probe allocates PHY/OTG state, chooses default mode from Kconfig, enables the interface clock, initializes extcon states, powers off the transceiver, registers the USB2 PHY, stores driver data, and requests the VBUS IRQ. Mode changes through sysfs stop the old mode, set `tahvo_mode`, and power host/peripheral mode only if the matching host or gadget is present. VBUS IRQs call `check_vbus_state()`, which reads Tahvo status, updates OTG state, connects/disconnects gadgets, sends PHY events, updates extcon, and notifies sysfs.

## Dependencies
The driver depends on Retu/Tahvo MFD register access, extcon provider APIs, clock APIs, IRQs, USB gadget VBUS helpers, legacy USB PHY/OTG APIs, and `CONFIG_TAHVO_USB_HOST_BY_DEFAULT` for default mode.

## Integration Points
It registers as `tahvo-usb`, exposes sysfs attributes `vbus` and `otg_mode`, provides extcon cables `EXTCON_USB` and `EXTCON_USB_HOST`, and supplies OTG `set_host`/`set_peripheral` callbacks.

## Risks
Mode switching is user-controlled through sysfs and depends on host/gadget registration order. `tahvo_usb_stop_host()` only changes state and does not power off by itself. Clock enable uses `clk_enable()` after devm get without prepare.

## Test/Build Signals
Build is controlled by `CONFIG_TAHVO_USB` and `MFD_RETU`. Runtime signals include PHY and extcon registration, VBUS IRQ handling, sysfs mode changes, gadget VBUS callbacks, and clock cleanup on remove.
