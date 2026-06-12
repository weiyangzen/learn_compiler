# Research: sources/linux/drivers/phy/phy-lgm-usb.c

## Purpose
This file implements the Intel LGM USB PHY using the legacy `usb_phy` subsystem. It handles PHY and controller resets, SRAM initialization, Type-C port-controller mux state, extcon orientation events, and VBUS regulator control.

## Important APIs/Data Structures
`struct tca_apb` wraps two PHY resets, a VBUS regulator, a work item, an embedded `struct usb_phy`, and state bits for regulator, initialization, and connection. Key callbacks are `phy_init()`, `phy_shutdown()`, `phy_set_vbus()`, `id_notifier()`, `vbus_notifier()`, and worker `tca_work()`.

## Control Flow
Probe allocates state, initializes work, fills `usb_phy` callbacks/notifiers, maps MMIO, gets the VBUS regulator, obtains controller and PHY reset controls, asserts reset lines, deasserts controller reset in-band, waits briefly, and registers with `usb_add_phy_dev()`. PHY init deasserts PHY resets, polls `SRAM_INIT_DONE`, marks external-load done, and either forces connected state without extcon or schedules work. The worker reads Type-C polarity and host connection state from extcon, writes TCPC connection/disconnection fields, and toggles VBUS. Shutdown flushes work, disables VBUS, writes disconnect/low-power state, and asserts PHY resets.

## Dependencies
It depends on legacy USB PHY APIs, extcon properties, regulators, reset controls, workqueues, MMIO, polling helpers, and platform driver infrastructure.

## Integration Points
USB host/device code integrates through `usb_add_phy_dev()`. Extcon host and polarity state drive Type-C mux programming. Board descriptions must provide MMIO, `vbus`, controller resets `apb`/`ctrl`, and PHY resets `phy31`/`phy`.

## Risks
The file uses legacy `usb_phy` rather than generic PHY, so integration differs from most files in this set. Missing extcon polarity returns an error and leaves work incomplete. Reset sequencing is hardware-sensitive, especially the explicit controller-reset comment.

## Test/Build Signals
Build signal is `USB_PHY`, regulator, reset, and extcon support. Runtime signals include SRAM init poll success, correct TCPC register writes for connect/disconnect, regulator state matching connection state, and clean removal via `usb_remove_phy()`.
