# Research: sources/linux/drivers/usb/renesas_usbhs/mod.h

## Purpose

This header defines the Renesas USBHS mode abstraction shared by common, host, gadget, and FIFO code. It describes interrupt snapshots, per-mode callback tables, module registration APIs, callback macros, and compile-time stubs for optional host/gadget support.

## Important APIs/Data Structures

`struct usbhs_irq_state` stores INTSTS0, INTSTS1, BRDYSTS, NRDYSTS, and BEMPSTS snapshots. `struct usbhs_mod` stores a mode name, start/stop callbacks, INTSTS0/INTSTS1 interrupt handlers, BRDY/BEMP pipe masks, and the parent `usbhs_priv`. `struct usbhs_mod_info` stores module pointers, current module, VBUS IRQ/getter callbacks, and common gadget-mode VBUS access.

The header declares module registration, lookup, mode switching, status decoding, autonomy/non-autonomy mode, and IRQ update APIs.

## Control Flow

The `usbhs_mod_call()` macro fetches the current module and calls a callback if present. `usbhs_mod_info_call()` does the same for module-info callbacks. Conditional declarations or no-op stubs for host/gadget probe/remove allow `mod.c` to compile regardless of optional mode support.

## Dependencies

It includes spinlock and Renesas USBHS platform definitions and depends on `common.h` for `struct usbhs_priv`. The optional host/gadget declarations depend on `CONFIG_USB_RENESAS_USBHS_HCD` and `CONFIG_USB_RENESAS_USBHS_UDC`.

## Integration Points

`common.c` uses module calls for hotplug start/stop. `mod.c` implements the declared APIs and IRQ dispatch. `fifo.c` updates `irq_bempsts` and `irq_brdysts`. `mod_host.c` and `mod_gadget.c` populate `struct usbhs_mod` callbacks and register themselves.

## Risks

The callback macros hide missing module/current-module cases by returning `-ENODEV` or zero depending on callback presence, so callers must understand which absence is fatal. Compile-time stubs can produce a driver with no active host or gadget mode if configuration is incomplete. `irq_bempsts` and `irq_brdysts` are owned by FIFO code but stored in the mode object, which makes lifecycle ordering important.

## Test/Build Signals

Build signals include successful compilation with host enabled, gadget enabled, both enabled, and either disabled. Runtime validation is visible through mode transitions, callback dispatch, interrupt mask updates, and correct no-op behavior for disabled modes.
