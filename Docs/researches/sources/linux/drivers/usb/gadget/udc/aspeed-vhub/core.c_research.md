# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/core.c

## Purpose

`core.c` is the top-level platform driver for the Aspeed vHub UDC. It probes hardware, allocates shared state and EP0 DMA buffers, initializes virtual ports and hub emulation, handles top-level interrupts, and removes the controller.

## Important APIs and Data Structures

The central object is `struct ast_vhub`, which holds register mappings, IRQ, clock/reset handles, EP0 DMA buffer block, port array, generic endpoint pool, masks, and lock. Shared helpers include `ast_vhub_done()`, `ast_vhub_nuke()`, `ast_vhub_alloc_request()`, and `ast_vhub_free_request()`.

## Control Flow

`ast_vhub_probe()` reads device-tree endpoint/port counts, maps registers, enables clock and reset, determines forced USB1 mode, masks interrupts, requests the IRQ, sets DMA mask from OF match data, allocates EP0 buffers for hub plus ports, initializes hub EP0, initializes each downstream gadget device, initializes hub emulation, and starts hardware through `ast_vhub_init_hw()`. The IRQ handler acknowledges status, dispatches generic endpoint ACKs, per-port device interrupts, hub EP0 events, and bus resume/suspend/reset. `ast_vhub_remove()` removes ports, masks interrupts, disconnects upstream, disables clock/reset, and frees EP0 buffers.

## Dependencies

It depends on platform device, OF, clock, reset, DMA coherent allocation, reg I/O, IRQ handling, and local `vhub.h` declarations.

## Integration Points

Per-port logic lives in `dev.c`, EP0 handling in `ep0.c`, generic endpoints in `epn.c`, and hub emulation in `hub.c`. The OF match table covers AST2400/2500/2600 with 32-bit DMA and AST2700 with 64-bit DMA.

## Risks

Interrupt dispatch assumes shared state remains valid; teardown guards against stale IRQs by clearing `ep0_bufs`. DMA mask and EP0 buffer layout must match hardware. Clock-stop-on-suspend is intentionally avoided because register access recovery is unresolved.

## Test and Build Signals

Build with `CONFIG_USB_ASPEED_VHUB`. Runtime signals include platform probe, "Initialized virtual hub" log, host-visible hub connection, each port registering as a UDC, interrupt handling for bus reset and EP0 setup, and clean remove with upstream disconnect and no DMA leaks.
