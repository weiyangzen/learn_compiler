# Research: sources/linux/drivers/power/supply/isp1704_charger.c

## Purpose
This file implements USB charger detection for NXP ISP1704/ISP1707 ULPI transceivers. It registers a USB power supply, reacts to USB PHY notifier events, distinguishes dedicated charging ports from USB/CDP-style supplies, and reports online/present/current information.

## Important APIs and Data Structures
`struct isp1704_charger` stores the platform device, power-supply descriptor, enable GPIO, USB PHY, notifier block, work item, model string, online/present state, and current limit.

Low-level helpers `isp1704_read()` and `isp1704_write()` access ULPI registers through `usb_phy_io_read()` and `usb_phy_io_write()`. Charger detection helpers manipulate ULPI function/OTG control and vendor `ISP1704_PWR_CTRL` bits.

The power-supply properties are `PRESENT`, `ONLINE`, `CURRENT_MAX`, `MODEL_NAME`, and `MANUFACTURER`.

## Control Flow
`isp1704_charger_probe()` gets the `"nxp,enable"` GPIO, obtains the USB PHY by phandle or USB2 type, powers the transceiver, verifies ULPI scratch/vendor/product IDs, registers a power supply named `"isp1704"`, initializes work, registers a USB notifier, disconnects an already-present gadget pullup, and schedules detection if VBUS is already present.

USB notifier events schedule `isp1704_charger_work()`. For `USB_EVENT_VBUS`, the worker powers the chip, performs charger detection once per insertion, sets type/current limit to DCP or USB, reconnects the gadget when appropriate, and may classify higher-current non-DCP as CDP. For `USB_EVENT_NONE`, it clears state, disconnects the gadget, and powers down.

## Dependencies
The driver depends on platform devices, GPIO descriptors, USB PHY/OTG/ULPI APIs, USB gadget APIs, workqueues, OF matching, and the power-supply class.

## Integration Points
Device-tree compatibles are `"nxp,isp1704"` and `"nxp,isp1707"`. Source-local registration uses `module_platform_driver(isp1704_charger_driver)` and a platform alias. It integrates tightly with the USB PHY notifier path and may manipulate gadget connect/disconnect state.

## Risks
The detection algorithm temporarily changes ULPI state and has comments noting charger detection should ideally be generic. Gadget pullup handling can disconnect already-enumerated devices, so load order matters. The worker uses a static mutex across instances. Remove unregisters the notifier and power supply but does not explicitly cancel pending work in the shown path, so event ordering matters.

## Test and Build Signals
Build signals visible in this source are `module_platform_driver()`, `MODULE_DEVICE_TABLE(of, ...)`, the platform alias, and module metadata. Runtime signals include successful ULPI scratch/product verification, model string such as `isp1704`, power-supply type changes on VBUS events, and correct gadget reconnect behavior. No file-local automated tests are present.
