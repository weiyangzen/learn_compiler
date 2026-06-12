# Research: sources/linux/drivers/phy/ti/phy-twl4030-usb.c

## Purpose
This file implements the TWL4030/TPS65950 USB transceiver driver for OMAP OTG systems. It exposes both generic PHY and legacy `usb_phy` interfaces, controls TWL USB registers over I2C, manages internal USB regulators, reports VBUS status, handles cable interrupts, and coordinates with MUSB through mailbox notifications.

## Important APIs and Data Structures
`struct twl4030_usb` stores the legacy PHY, device, three USB regulators, lock, USB mode, IRQ, link status, connection counters, runtime PM flags, MUSB mailbox state, and delayed ID workaround work. Register access helpers wrap `twl_i2c_read_u8()`/`twl_i2c_write_u8()`, with `twl4030_i2c_write_u8_verify()` retrying verified writes. Generic PHY ops implement init and power on/off; USB OTG callbacks set host/peripheral pointers.

## Control Flow
Probe reads `usb_mode` from DT or platform data, allocates OTG state, creates generic PHY/provider, initializes regulator programming, registers the legacy USB PHY, creates a read-only `vbus` sysfs attribute, enables autosuspended runtime PM, requests the threaded USB IRQ, optionally creates a legacy lookup, and releases the runtime PM reference. Runtime resume enables regulators, powers the PHY, enables clock bits, grants I2C access, sets ULPI mode, and waits 50 ms. IRQ processing reads hardware conditions, updates link state and VBUS-supplied flag, manages runtime PM references on cable connect/disconnect, calls `musb_mailbox()`, schedules the ID workaround for host mode, and notifies sysfs.

## Dependencies
The driver depends on TWL MFD I2C APIs, regulator framework, generic PHY, legacy USB PHY/OTG APIs, MUSB mailbox API, runtime PM, IRQ handling, workqueues, sysfs device attributes, and optional OF matching.

## Integration Points
MUSB receives cable state through `musb_mailbox()`. Legacy consumers discover the USB PHY via `usb_add_phy_dev()` and optional platform lookup. Board configuration supplies `usb_mode`, regulators `usb1v5`, `usb1v8`, and `usb3v1`, and the platform IRQ. Userspace can observe VBUS through the `vbus` sysfs attribute and uevents.

## Risks
The driver mixes generic PHY, legacy USB PHY, runtime PM, IRQ, workqueue, and regulator state, making ordering bugs possible. MUSB mailbox failure leaves `musb_mailbox_pending` set for retry, but sustained failures can stall state propagation. Register writes over TWL I2C are retried but still may fail; some write failures are only warned. The optional legacy lookup uses an `err` variable that is only initialized when platform data is present.

## Test and Build Signals
Build coverage requires TWL MFD, regulator, MUSB/USB PHY, and generic PHY APIs. Probe signals include successful regulator acquisition, IRQ request, PHY/provider registration, and sysfs file creation. Runtime validation includes cable attach/detach IRQs, VBUS sysfs changes, MUSB role changes, autosuspend after disconnect, resume restoring ULPI mode, and clean remove powering down the OTG block.
