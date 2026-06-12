# Research: sources/linux/drivers/usb/atm/xusbatm.c

## Purpose
This file implements a generic, parameter-driven USB ATM mini-driver for DSL modems initialized outside the kernel. It lets users specify vendor/product IDs, endpoints, padding, and altsettings as module parameters, then delegates ATM data handling to `usbatm`.

## Important APIs and Data Structures
`XUSBATM_PARM()` declares parallel arrays for up to `XUSBATM_DRIVERS_MAX` device descriptions. `xusbatm_drivers[]` stores generated `struct usbatm_driver` entries, and `xusbatm_usb_ids[]` stores generated USB ID table entries. `xusbatm_find_intf()` locates an interface containing a requested endpoint at an altsetting. `xusbatm_capture_intf()` claims and sets an interface. `xusbatm_atm_start()` assigns a random ESI with `eth_random_addr()`.

## Control Flow
Module init validates that required parameter arrays have matching lengths, normalizes endpoint directions, fills USB ID and `usbatm_driver` arrays, and registers a USB driver. On probe, the selected generated driver is passed to `usbatm_usb_probe()`. Bind locates RX and TX interfaces/endpoints, rejects unrelated interface probes or altsetting conflicts, claims any secondary interface, and sets requested altsettings. Unbind releases all interfaces claimed by this `usbatm` instance.

## Dependencies
The file depends on USB core, `usbatm`, Ethernet helper `eth_random_addr()`, and correct user-supplied module parameters. It assumes device firmware or mode setup has already been done by userspace when needed.

## Integration Points
It registers USB driver `xusbatm` with a runtime-generated ID table. It integrates with `usbatm` through generated mini-driver records and with userspace through module parameters rather than hard-coded device IDs.

## Risks
Parameter mismatch prevents module load, while incorrect endpoint, padding, or altsetting values can bind the wrong interface or corrupt ATM cell framing. Random MAC/ESI assignment may not be stable across boots. The driver provides no firmware loading or device-specific status management.

## Test and Build Signals
Build coverage requires `USB_XUSBATM` and `USB_ATM`. Runtime tests should cover malformed parameters, one-interface and two-interface devices, altsetting conflicts, generated ID matching, random ESI assignment, and clean release of claimed interfaces on disconnect or bind failure.
