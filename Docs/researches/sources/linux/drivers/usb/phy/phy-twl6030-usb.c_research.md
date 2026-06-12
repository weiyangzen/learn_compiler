# Research: sources/linux/drivers/usb/phy/phy-twl6030-usb.c

## Purpose

This file implements the TWL6030 USB transceiver companion driver used with OMAP/MUSB USB support. It configures the TWL6030 USB LDO/comparator block, reports VBUS and ID status to MUSB through `musb_mailbox()`, exposes a sysfs `vbus` state attribute, and provides `phy_companion` callbacks for VBUS driving and SRP.

## Important APIs/Data Structures

`struct twl6030_usb` stores the `phy_companion`, device, spinlock, USB regulator, delayed initial status work, deferred VBUS work, two IRQs, MUSB link state, regulator sleep state, and requested VBUS drive state. The companion callbacks are `twl6030_set_vbus()` and `twl6030_start_srp()`, installed through `omap_usb2_set_comparator()`.

The platform driver is `twl6030_usb_driver`, matched by `ti,twl6030-usb`, with `twl6030_usb_probe()` and `twl6030_usb_remove()`. The file uses `twl6030_writeb()` and `twl6030_readb()` wrappers around TWL I2C register access.

## Control Flow

Probe requires a device-tree node, allocates state, reads two IRQ resources, registers the companion with the OMAP USB2 PHY, initializes the lock, configures TWL6030 LDO/USB comparators, registers threaded ID and VBUS IRQs, unmasks TWL interrupt sources, and schedules delayed status detection.

The VBUS IRQ reads `STS_HW_CONDITIONS` and charger `CONTROLLER_STAT1`, enables `usb3v3` when VBUS is detected, updates `linkstat`, sends `MUSB_VBUS_VALID` or `MUSB_VBUS_OFF` to MUSB, disables the regulator when leaving asleep state, and notifies the `vbus` sysfs attribute. The OTG ID IRQ detects grounded ID, enables the regulator, flips ID interrupt polarity, sends `MUSB_ID_GROUND`, or re-arms the opposite edge when ID is released.

VBUS driving from atomic paths is deferred through `otg_set_vbus_work()`, which programs `CHARGERUSB_CTRL1` boost mode. Removal cancels work, masks interrupts, frees IRQs, and releases the regulator.

## Dependencies

The file depends on TWL MFD register access, TWL6030 interrupt mask helpers, regulator consumer APIs, MUSB mailbox/status definitions, OMAP USB2 comparator registration, platform IRQs, sysfs attribute groups, and workqueues.

## Integration Points

The OMAP USB2 PHY consumes the `phy_companion` callbacks to request SRP or VBUS drive. MUSB consumes link status transitions through `musb_mailbox()`. Userspace can read `/sys/.../vbus` to observe `vbus`, `id`, `none`, or `UNKNOWN`. Device tree provides the platform node and two interrupts.

## Risks

The driver uses manual `request_threaded_irq()`/`free_irq()` and manual `regulator_get()`/`regulator_put()`, so failure and remove paths must stay balanced. Link status updates are partly protected by a spinlock for sysfs reads, but IRQ handlers also modify state and call mailbox paths. IRQ polarity is toggled by direct register writes, so stale latch or mask state can miss ID transitions. Probe defers only when the OMAP PHY comparator is not ready; other resource failures are fatal.

## Test/Build Signals

Build coverage requires TWL MFD, regulator, MUSB, OMAP USB PHY, and OF support. Runtime signals include successful comparator registration, successful LDO initialization, two requested IRQs, "Initialized TWL6030 USB module", correct `vbus` sysfs output, and MUSB mailbox notifications for VBUS valid/off and ID ground. Hardware testing should exercise B-device cable insertion/removal, host cable ID grounding, SRP, VBUS boost enable/disable, and driver removal with pending work.
