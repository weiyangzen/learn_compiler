# Research: sources/linux/drivers/usb/phy/phy-gpio-vbus-usb.c

## Purpose
This file implements a simple GPIO-based VBUS-sensing USB PHY for peripheral-only B-device controllers with internal transceivers. It can also control a pullup GPIO and a VBUS draw regulator.

## Important APIs/Data Structures
`struct gpio_vbus_data` stores VBUS and pullup GPIOs, `struct usb_phy`, regulator, delayed work, cached VBUS state, IRQ, and current draw. Important functions are `gpio_vbus_work()`, `gpio_vbus_irq()`, `gpio_vbus_set_peripheral()`, `gpio_vbus_set_power()`, `gpio_vbus_set_suspend()`, and `gpio_vbus_probe()`.

## Control Flow
Probe allocates PHY/OTG state, gets the required `vbus` GPIO, resolves IRQ from resource or GPIO, gets optional `pullup` GPIO and `vbus_draw` regulator, requests the IRQ, initializes delayed work, and registers a USB2 PHY. IRQ handling schedules delayed work after VBUS changes when a gadget is bound. Work reads VBUS, updates OTG state, connects or disconnects the gadget, controls pullup, adjusts regulator current, and notifies PHY listeners.

## Dependencies
It depends on GPIO descriptors, IRQs, delayed work, regulator APIs, USB gadget VBUS helpers, legacy USB PHY/OTG APIs, and optional PM wake IRQ support.

## Integration Points
It matches `gpio-usb-b-connector` for devices that do not support role switching. Peripheral controller drivers bind through the OTG `set_peripheral` callback and receive VBUS connect/disconnect callbacks.

## Risks
The driver relies on both-edge IRQ triggering and a fixed 100 ms debounce delay. It is explicitly not for role-switch-capable OTG devices. Regulator failures during current updates are silently ignored after early return.

## Test/Build Signals
Build is controlled by `CONFIG_USB_GPIO_VBUS`. Runtime signals include successful GPIO/IRQ acquisition, PHY registration, VBUS edge detection, gadget connect/disconnect callbacks, notifier events, and current limit regulator behavior.
