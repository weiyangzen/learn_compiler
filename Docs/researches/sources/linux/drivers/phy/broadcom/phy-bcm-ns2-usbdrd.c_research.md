# Research: sources/linux/drivers/phy/broadcom/phy-bcm-ns2-usbdrd.c

## Purpose
This driver controls the Broadcom Northstar2 USB2 dual-role PHY. It manages host/device mode selection, PLL/power sequencing, extcon cable state, and GPIO interrupt-driven role changes.

## Important APIs/Data Structures
`struct ns2_phy_driver` stores four MMIO regions, extcon device, ID/VBUS GPIOs and IRQs, debounce state, delayed work, and shared data. `struct ns2_phy_data` stores the generic PHY and next role state. PHY ops implement `.init`, `.power_on`, and `.power_off`. `usb_extcon_cable[]` declares `EXTCON_USB` and `EXTCON_USB_HOST`.

## Control Flow
Probe maps named resources `icfg`, `rst-ctrl`, `crmu-ctrl`, and `usb2-strap`, gets ID and VBUS GPIOs, allocates/registers extcon, configures debounce or delayed-work fallback, requests GPIO IRQs, shuts down ports, creates the PHY, registers a simple provider, and queues initial extcon work. The work handler reads ID/VBUS and sets extcon states, updates `new_state`, and calls `connect_change()`. Init writes FSM host/device mode bits based on `new_state`. Power-on uses different register sequences for device versus host, waits for PLL lock, deasserts reset, and sets over-current polarity in host mode. Power-off clears core-ready/device mode and disables FSM modes.

## Dependencies
The driver depends on generic PHY, extcon, GPIO descriptors, IRQs, delayed workqueues, MMIO, polling helpers, OF, and platform named resources.

## Integration Points
The compatible string is `brcm,ns2-drd-phy`. It integrates with USB role detection through ID/VBUS GPIOs and publishes role state through extcon while also providing a PHY to USB controller code.

## Risks
Role state is driven asynchronously by delayed work and can race consumer power sequencing if consumers assume immediate extcon updates. PLL lock timeout fails power-on. GPIO polarity/DT mistakes can invert host/device detection. There is no explicit remove cancellation for queued work in this file.

## Test/Build Signals
Runtime signals include successful extcon registration, IRQ delivery on cable changes, correct EXTCON_USB/USB_HOST states, PLL lock success, and working host/device USB enumeration.
