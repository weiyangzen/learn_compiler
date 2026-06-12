# Research: sources/linux/drivers/usb/gadget/function/f_serial.c

## Purpose

`f_serial.c` implements a generic vendor-specific USB serial gadget function. It exposes a simple raw byte stream over one interface with two bulk endpoints and delegates line discipline and TTY integration to the `u_serial` generic serial layer.

## Important APIs/Data Structures

`struct f_gser` embeds `struct gserial port` and tracks the assigned data interface ID and `ttyGS` port number. The function descriptor model is intentionally small: one vendor-specific interface with bulk IN and OUT endpoints for full speed, high speed, and super speed. `gser_string_defs` provides the "Generic Serial" interface string.

The configfs instance type is `struct f_serial_opts`. It exposes read-only `port_num` and, when `CONFIG_U_SERIAL_CONSOLE` is enabled, a `console` attribute routed to `gserial_set_console()` and `gserial_get_console()`.

## Control Flow

`gser_alloc_inst()` allocates a generic serial line with `gserial_alloc_line()`, initializes the configfs group, and records the port number. `gser_alloc()` allocates a `struct f_gser`, copies the port number, and installs composite callbacks.

`gser_bind()` assigns the string ID if needed, allocates one interface ID, autoconfigures bulk endpoints, mirrors endpoint addresses into high/super-speed descriptors, and assigns descriptors. `gser_set_alt()` treats alt 0 as activation or reset: it disconnects an already enabled port, configures endpoint descriptors by speed if needed, and calls `gserial_connect()`. `gser_disable()` disconnects the serial port, while suspend/resume forward to `gserial_suspend()` and `gserial_resume()`. `gser_get_status()` advertises function remote wake capability/status.

## Dependencies

The driver depends on USB composite/gadget APIs and `u_serial.h` for serial line allocation, endpoint-backed TTY transport, suspend/resume, and optional console handling. It assumes host-side support for a vendor-specific two-bulk-endpoint serial function because this is not CDC ACM.

## Integration Points

The function registers as `gser` through `DECLARE_USB_FUNCTION_INIT()`. It integrates with configfs as a serial function instance, with `/dev/ttyGS*` through `u_serial`, and with the USB composite framework through bind, set-alt, disable, suspend, resume, get-status, unbind, and free callbacks.

## Risks

Interoperability is weaker than CDC ACM because the interface is vendor-specific and has no standard control model. Static descriptors are patched during bind, so multiple instances rely on per-function descriptor assignment. `gser_set_alt()` assumes alt 0 and does not explicitly validate `intf` or `alt`, so it relies on composite routing and descriptor shape. Endpoint configuration failure must clear both endpoint descriptors before returning `-EINVAL`.

## Test/Build Signals

Build signals include successful compilation with `u_serial` and optional console support. Runtime tests should create a `gser` function, confirm `port_num`, enumerate the vendor-specific interface at FS/HS/SS, open the corresponding `ttyGS` line, transfer bytes in both directions, test disable/re-enable, and verify suspend/resume and function status behavior when supported.
