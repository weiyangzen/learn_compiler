# Research: sources/linux/drivers/usb/gadget/legacy/printer.c

## Purpose

`printer.c` is the legacy composite wrapper for the USB printer gadget. It exposes one printer-class function and lets hosts interact with the backing printer character-device implementation supplied by `f_printer`.

## Important APIs and Data Structures

The file defines `device_desc`, `printer_cfg_driver`, static product/serial/PNP strings, and global `fi_printer`/`f_printer` handles. Module parameters include `iSerialNum`, `iPNPstring`, and `qlen`, which controls the number of 8 KiB endpoint buffers requested by the printer function.

## Control Flow

`printer_bind()` obtains the `printer` function instance, fills `struct f_printer_opts` with minor number, queue length, and PNP string, assigns string IDs, allocates an optional OTG descriptor, and registers one configuration. `printer_do_config()` resets endpoint autoconfiguration, marks the gadget self-powered, adds OTG descriptors if needed, gets the function object, and adds it to the configuration. `printer_unbind()` drops the function, instance, and OTG descriptor.

## Dependencies

It depends on USB composite core, USB gadget APIs, `linux/usb/g_printer.h`, and `u_printer.h`. Descriptor override options come from `USB_GADGET_COMPOSITE_OPTIONS()`.

## Integration Points

The local wrapper integrates with the function driver through `struct f_printer_opts`. Host-facing behavior is supplied by `f_printer`, including the printer class descriptors and device node plumbing.

## Risks

PNP string allocation ownership is delegated to printer function cleanup, including some error paths. Queue length directly affects memory usage and throughput. Self-powered and OTG bits are set by the wrapper, so descriptor attributes must match board power reality.

## Test and Build Signals

Build with printer function support. Runtime checks should bind `g_printer`, enumerate one printer configuration, verify PNP string responses, exercise host print data in both directions expected by the function, vary `qlen`, and unload after custom `iPNPstring` to validate cleanup.
