# Research: sources/linux/drivers/usb/renesas_usbhs/Makefile

## Purpose

This Makefile defines how the Renesas USBHS controller driver is assembled. It builds one composite `renesas_usbhs.o` object from common core, pipe/FIFO engines, SoC callbacks, and optional host/gadget modules.

## Important APIs/Data Structures

The key build variables are `obj-$(CONFIG_USB_RENESAS_USBHS)` and `renesas_usbhs-y`. The always-linked objects are `common.o`, `mod.o`, `pipe.o`, `fifo.o`, `rcar2.o`, `rcar3.o`, `rza.o`, and `rza2.o`. Conditional blocks append `mod_host.o` when `CONFIG_USB_RENESAS_USBHS_HCD` is set and `mod_gadget.o` when `CONFIG_USB_RENESAS_USBHS_UDC` is set.

## Control Flow

Kbuild first decides whether to build `renesas_usbhs.o` from the top-level symbol. It then evaluates the host and gadget symbols and appends their implementation files to the composite object as needed.

## Dependencies

The Makefile depends on Kconfig symbols supplied elsewhere in the USB subsystem. It assumes all always-linked SoC variant objects provide platform info used by `common.c`'s OF match table.

## Integration Points

`common.c` provides the platform driver and includes the SoC platform-info headers for objects linked here. `mod.c` has compile-time fallbacks for missing HCD/UDC support, matching the conditional object inclusion here.

## Risks

The always-linked list includes SoC support beyond the files in this work item, such as `rza2.o`; removing it would break compatibles handled by `common.c`. Host and gadget support are controlled by separate symbols, so a build can produce a core without one of those operating modes. Misalignment between Kconfig and these conditional blocks could leave unresolved symbols or inactive mode registration.

## Test/Build Signals

Build signals are the presence of `renesas_usbhs.o` or `renesas_usbhs.ko` and inclusion of `mod_host.o`/`mod_gadget.o` only when their respective symbols are enabled. A useful compile check is building all three combinations: core plus gadget, core plus host, and dual mode.
