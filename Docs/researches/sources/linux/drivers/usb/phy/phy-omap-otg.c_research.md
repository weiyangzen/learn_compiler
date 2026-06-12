# Research: sources/linux/drivers/usb/phy/phy-omap-otg.c

## Purpose
This file implements an OMAP1 USB OTG control helper. It translates extcon USB and USB-host cable state into OMAP OTG controller output bits that represent ID, VBUS, session-valid, and session-end conditions.

## Important APIs/Data Structures
`struct otg_device` stores mapped register base, cached ID and VBUS state, extcon device, and notifier blocks. Important functions are `omap_otg_ctrl()`, `omap_otg_set_mode()`, `omap_otg_id_notifier()`, `omap_otg_vbus_notifier()`, and `omap_otg_probe()`.

## Control Flow
Probe requires platform data with an extcon name, obtains the extcon, maps the controller resource, registers notifiers for `EXTCON_USB_HOST` and `EXTCON_USB`, reads initial extcon state, writes initial OTG control bits, logs revision/state, and stores driver data. Notifier callbacks update cached state and call `omap_otg_set_mode()`.

## Dependencies
It depends on OMAP1 USB platform data, extcon, platform MMIO resources, and basic platform driver support.

## Integration Points
It registers as `omap_otg`. It consumes extcon cable state and programs the OMAP OTG controller register at `OMAP_OTG_CTRL`, making external transceiver state visible to the controller.

## Risks
The mode logic only writes in handled combinations and does not explicitly clear outputs for every possible state beyond the mask in `omap_otg_ctrl()`. It requires legacy platform data rather than pure DT configuration.

## Test/Build Signals
Build is controlled by `CONFIG_OMAP_OTG`. Runtime signals include successful extcon lookup, notifier registration, revision log, and correct controller output changes when USB/USB-host extcon states toggle.
