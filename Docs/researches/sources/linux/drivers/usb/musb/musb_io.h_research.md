# Research: sources/linux/drivers/usb/musb/musb_io.h

## Purpose
`musb_io.h` defines the register and FIFO I/O abstraction layer for MUSB. It lets the common core use generic MUSB register names while platform glue supplies variant-specific endpoint offsets, FIFO offsets, bus-control offsets, FIFO copy routines, data-toggle helpers, and low-level read/write functions.

## Important APIs/data structures
- `struct musb_io` contains platform hooks: `ep_offset`, `ep_select`, `fifo_offset`, `read_fifo`, `write_fifo`, `busctl_offset`, `get_toggle`, and `set_toggle`.
- `musb_ep_select(_mbase, _epnum)` dispatches to `musb->io.ep_select`.
- Global function pointers `musb_readb`, `musb_writeb`, `musb_clearb`, `musb_readw`, `musb_writew`, and `musb_clearw` allow byte/word register access to be platform-overridden.
- `musb_readl()` and `musb_writel()` are declared as fixed functions for 32-bit register access.

## Control flow
The file is a declaration-only interface. Runtime control flow is inverted: platform glue initializes the hooks, then common host/gadget/core code calls the generic helpers. For indexed endpoint implementations, `ep_select` changes the active endpoint and `ep_offset` may ignore the endpoint number; for flat register maps, offsets can be endpoint-specific.

## Dependencies
It includes `linux/io.h` and refers to MUSB host/gadget structures such as `struct musb_hw_ep`, `struct musb_qh`, and `struct urb`. It depends on platform code to populate the function pointers before common transfer paths touch hardware.

## Integration points
Common transfer code in `musb_host.c`, `musb_gadget.c`, `musb_gadget_ep0.c`, `musb_regs.h`, and DMA code uses these hooks for all controller register and FIFO access. Platform glue such as `sunxi.c` supplies custom read/write translation for non-standard layouts; OMAP-like platforms can use conventional offsets while still supplying platform ops through the MUSB core.

## Risks
- `musb_ep_select` macro assumes a visible local `musb` pointer; misuse in scopes without that variable will not compile.
- Global read/write function pointers are shared process-wide inside the driver, so platforms with unusual global state must avoid conflicting multiple-controller assumptions.
- Incorrect `busctl_offset` or endpoint offset hooks can redirect host hub/device addressing or FIFO programming to wrong registers.
- Toggle helpers are part of host data integrity; wrong implementations can break bulk/interrupt retry behavior.

## Test/build signals
Build signals include successful compilation of platform glue that fills `struct musb_io`/platform ops and common code that calls the hooks. Runtime signals are correct register tracing, endpoint selection behavior, FIFO reads/writes, host data-toggle preservation, and platform-specific enumeration on controllers with non-standard register maps.
