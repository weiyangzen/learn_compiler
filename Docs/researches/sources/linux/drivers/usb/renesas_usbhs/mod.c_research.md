# Research: sources/linux/drivers/usb/renesas_usbhs/mod.c

## Purpose

This file manages Renesas USBHS operating modules: host, gadget, current-mode selection, autonomy VBUS detection, top-level IRQ handling, and interrupt callback programming.

## Important APIs/Data Structures

Public in-driver APIs include `usbhs_mod_autonomy_mode()`, `usbhs_mod_non_autonomy_mode()`, `usbhs_mod_register()`, `usbhs_mod_get()`, `usbhs_mod_get_current()`, `usbhs_mod_is_host()`, `usbhs_mod_change()`, `usbhs_mod_probe()`, `usbhs_mod_remove()`, status accessors, and `usbhs_irq_callback_update()`.

`struct usbhs_mod` holds mode callbacks and per-mode interrupt handlers/masks. `struct usbhs_mod_info` holds the host/gadget module pointers, current module pointer, VBUS IRQ callback, and VBUS getter.

## Control Flow

Probe installs host and gadget modules through `usbhs_mod_host_probe()` and `usbhs_mod_gadget_probe()`, then requests the shared USBHS IRQ. Mode selection is handled by `usbhs_mod_change()`, which changes `info->curt`; actual start/stop is driven by `common.c` hotplug flow.

The IRQ handler snapshots INTSTS and pipe status registers under the lock, acknowledges hardware interrupt bits with required mask constants, clears BRDY/NRDY/BEMP status, and fans out callbacks: VBUS autonomy, device-state, control-stage, BEMP, BRDY, attach, detach, setup ACK, and setup error.

`usbhs_irq_callback_update()` disables interrupt enables, clears per-pipe enable masks, writes new BEMP/BRDY masks from the current module, then reenables INTENB0/INTENB1 bits matching installed callbacks.

## Dependencies

The file depends on common register definitions, spin locking, interrupt APIs, and optional host/gadget modules controlled by configuration. It expects `common.c` to provide hotplug scheduling and power/mode sequencing.

## Integration Points

`common.c` selects modules and calls their start/stop callbacks. `fifo.c` installs ready/empty callbacks and pipe masks on the current module. `mod_host.c` and `mod_gadget.c` register their `struct usbhs_mod` instances and provide interrupt callbacks. Autonomy mode uses `INTSTS0.VBSTS` when no external VBUS callback is available.

## Risks

`usbhs_mod_is_host()` returns `-EINVAL` when no module is current, but some paths use it as a boolean, so no-current state must be carefully controlled. IRQ clear ordering is hardware-sensitive and documented as picky; reordering can lose or repeat interrupts. Host-only INTSTS1 access is conditional, so incorrect current module state can mask host attach/detach/setup events. Callback masks must be updated whenever FIFO handlers enable or disable per-pipe interrupts.

## Test/Build Signals

Build validation includes configurations with host and/or gadget modules compiled out, relying on inline stubs from `mod.h`. Runtime signals include successful IRQ request, correct module registration, VBUS-triggered hotplug in autonomy mode, BRDY/BEMP callbacks during transfers, host attach/detach callbacks, and absence of spurious "debug irq" errors from FIFO handlers.
