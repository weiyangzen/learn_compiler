# Research: sources/linux/drivers/usb/gadget/function/u_printer.h

## Purpose
This header defines option state for the USB printer gadget function.

## Important APIs and Data Structures
`struct f_printer_opts` embeds a USB function instance, stores the printer minor number, IEEE 1284 PNP string pointer and ownership flag, USB request queue length, mutex, and reference count.

## Control Flow
The printer function allocates this option object, configfs sets the PNP string and queue length before bind, bind creates the printer character device and USB descriptors, and unbind/free paths release allocated string storage if `pnp_string_allocated` is set.

## Dependencies
The header depends on USB composite declarations. Character-device, endpoint, and request handling are supplied by the printer function implementation.

## Integration Points
`f_printer.c` uses this struct as configfs/function-instance state. The `minor` maps to the userspace printer gadget node, `pnp_string` is returned to host printer-class requests, and `q_len` controls data-path buffering.

## Risks
The PNP string has explicit ownership tracking, so allocation/free paths must match. Queue length affects memory use and throughput. Configfs mutations must be serialized and should be blocked while `refcnt` indicates the function is active.

## Test and Build Signals
Build signal is printer gadget compilation. Runtime checks include configfs attribute writes, host printer-class enumeration with expected PNP string, `/dev/g_printer*` operation, bidirectional data transfer, and clean minor/string cleanup on unbind.
