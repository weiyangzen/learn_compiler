# Research: sources/linux/drivers/usb/gadget/legacy/dbgp.c

## Purpose
This file implements the EHCI Debug Port gadget `g_dbgp`. Unlike most legacy gadgets, it registers a raw `usb_gadget_driver` and manually handles the small descriptor and setup protocol for USB debug mode.

## Important APIs and Data Structures
The central state is the static `dbgp` structure containing the gadget, ep0 request, IN/OUT endpoints, and optional `gserial` object. Key descriptors are `device_desc`, `dbg_desc`, `i_desc`, and `o_desc`. Important callbacks include `dbgp_bind()`, `dbgp_unbind()`, `dbgp_setup()`, `dbgp_disconnect()`, and mode-specific endpoint completion or serial connection helpers.

## Control Flow
Bind allocates an ep0 request, optional serial state, a TTY line, and autoconfigures two bulk debug endpoints with 8-byte max packets. `dbgp_setup()` handles `GET_DESCRIPTOR` for the device and debug descriptors and `SET_FEATURE USB_DEVICE_DEBUG_MODE`. In printk mode it enables endpoints and continually requeues OUT requests that are printed to the kernel log. In serial mode it connects the endpoints to `gserial`. Disconnect/reset disables endpoints or disconnects the serial function.

## Dependencies
The file depends on low-level USB gadget APIs, endpoint autoconfiguration, Chapter 9 descriptor constants, optional `u_serial.h`, and Kconfig mode symbols `USB_G_DBGP_PRINTK` or `USB_G_DBGP_SERIAL`.

## Integration Points
`legacy/Kconfig` exposes a choice between printk and serial modes under `USB_G_DBGP`. The legacy Makefile builds it as `g_dbgp`. In serial mode it integrates with the gadget serial line allocator; in printk mode it is self-contained endpoint I/O.

## Risks
Manual setup handling is easy to break because it bypasses libcomposite. The code mutates `wLength` for oversized IN descriptor requests by casting away const, which is unusual and should be treated carefully. Endpoint request cleanup differs by mode. The debug endpoints use fixed debug max packet sizing and depend on successful endpoint autoconfiguration.

## Test and Build Signals
Build signals include both printk and serial mode variants. Runtime signals include successful `GET_DESCRIPTOR` responses for device/debug descriptors, debug-mode feature setup, OUT data reaching printk or `/dev/ttyGS*`, and no endpoint/request leaks on disconnect or module unload.
