# Research: sources/linux/drivers/usb/mtu3/Makefile

## Purpose
This Makefile defines how the MediaTek MTU3 driver is assembled from platform, host, gadget, dual-role, tracing, and debugfs components.

## Important APIs and Data Structures
`obj-$(CONFIG_USB_MTU3) += mtu3.o` builds one composite driver. `mtu3-y` always starts with `mtu3_plat.o`, then conditionally adds trace, host, gadget/QMU/core, dual-role, and debugfs objects.

## Control Flow
Kbuild includes `mtu3_host.o` for host or dual-role builds, includes `mtu3_core.o`, `mtu3_gadget_ep0.o`, `mtu3_gadget.o`, and `mtu3_qmu.o` for gadget or dual-role builds, and includes `mtu3_dr.o` only for dual-role. Debug builds add `-DDEBUG`; trace compilation gets an include path for `define_trace.h`.

## Dependencies
The Makefile depends on `CONFIG_USB_MTU3*`, `CONFIG_TRACING`, and `CONFIG_DEBUG_FS`. It also depends on the Kbuild composite-object model and trace include path conventions.

## Integration Points
It maps Kconfig mode selection to the symbols used by `mtu3_dr.h` stubs and real implementations. `mtu3_plat.o` remains the common platform driver entrypoint across modes.

## Risks
The platform file calls host, gadget, and dual-role helpers through conditionally compiled APIs. Object selection must match the inline stubs in `mtu3_dr.h`; otherwise links or runtime mode support would fail.

## Test and Build Signals
Expected build output is one MTU3 driver object with object membership matching configuration. Link success confirms that platform calls to host/gadget/role/debugfs helpers resolve to either real functions or inline stubs.
