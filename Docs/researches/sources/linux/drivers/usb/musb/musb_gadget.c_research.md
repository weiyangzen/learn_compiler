# Research: sources/linux/drivers/usb/musb/musb_gadget.c

## Purpose
`musb_gadget.c` implements the MUSB peripheral/gadget side for non-control endpoints plus gadget controller registration and lifecycle. It adapts Linux gadget `usb_ep` and `usb_gadget` operations to MUSB endpoint FIFOs, DMA channels, interrupt enables, OTG state, runtime PM, and gadget-driver callbacks.

## Important APIs/data structures
- Exports the gadget-side IRQ entry points declared in `musb_gadget.h`: `musb_g_tx()`, `musb_g_rx()`, `musb_g_reset()`, `musb_g_suspend()`, `musb_g_resume()`, `musb_g_wakeup()`, `musb_g_disconnect()`, `musb_gadget_setup()`, and `musb_gadget_cleanup()`.
- `musb_ep_ops` backs normal gadget endpoints with `.enable`, `.disable`, `.queue`, `.dequeue`, `.set_halt`, `.set_wedge`, `.fifo_status`, and `.fifo_flush`.
- `musb_gadget_operations` backs the UDC with frame, wakeup, self-powered, VBUS draw, pullup, and `udc_start`/`udc_stop` hooks.
- `struct musb_request` wraps `struct usb_request` with endpoint, direction, endpoint number, and DMA mapping state.
- `struct musb_ep` stores the gadget endpoint view, current descriptor, request queue, DMA channel, stall/wedge state, and high-bandwidth multiplier.

## Control flow
Request submission starts in `musb_gadget_queue()`: it validates the request, gets runtime PM, maps a DMA buffer if possible, appends the request to `req_list`, and schedules resume work to call `musb_ep_restart()` when the request reaches the queue head. `musb_ep_restart()` selects the endpoint and either starts IN transfer handling through `txstate()` or flushes/prepares an OUT FIFO.

IN data movement is split between `txstate()` and `musb_g_tx()`. `txstate()` checks endpoint enable/stall/DMA state, decides between DMA and PIO, programs TXCSR, and writes FIFO data when DMA is unavailable or rejected. `musb_g_tx()` is the interrupt-side continuation: it clears sent-stall/underrun conditions, accounts DMA completion, emits a terminating zero-length packet when required, gives completed requests back, then starts the next queued request.

OUT data movement is split between `rxstate()` and `musb_g_rx()`. `rxstate()` reads RXCSR/RXCOUNT, tries CPPI/Inventra/UX500/TUSB DMA modes when the request buffer is mapped, falls back to PIO FIFO reads, clears RXPKTRDY, and completes on buffer-full or short-packet termination. `musb_g_rx()` handles the interrupt preamble, DMA completion accounting, overrun/stall cleanup, and reselects the endpoint after giveback because callbacks can release the MUSB lock.

Endpoint enable/disable configures TXMAXP/RXMAXP, interrupt-enable masks, FIFO flushes, data-toggle reset, ISO/INT flags, DMA channel allocation, and endpoint descriptor ownership. Disable calls `nuke()` to abort DMA and complete all queued requests with shutdown status.

UDC setup initializes endpoint objects through `init_peripheral_ep()` and `musb_g_init_endpoints()`, registers with `usb_add_gadget_udc()`, and installs gadget ops. `udc_start` sets role/PHY state and starts MUSB; `udc_stop` stops HNP, VBUS draw, controller operation, PHY mode, and gadget state. Reset/suspend/resume/disconnect paths translate bus events into gadget callbacks and OTG state updates.

## Dependencies
This file depends on `musb_core.h` for core state, endpoint hardware structures, platform hooks, lock ownership, role helpers, and DMA helpers. It uses `musb_trace.h` request tracepoints, `musb_regs.h` constants through core includes, Linux gadget APIs, DMA mapping APIs, PM runtime, and the MUSB DMA controller interface.

## Integration points
The MUSB core interrupt dispatcher calls `musb_g_tx()` and `musb_g_rx()` for endpoint interrupts and calls reset/suspend/resume/disconnect handlers for USB bus events. Gadget class drivers interact through `usb_ep_ops` and `usb_gadget_ops`. Platform glue contributes DMA availability, PHY/VBUS behavior, and idle policy through core/platform callbacks. EP0 handling in `musb_gadget_ep0.c` reuses `musb_alloc_request()`, `musb_free_request()`, `musb_g_giveback()`, and `musb_ep_restart()`.

## Risks
- DMA and CSR programming order is hardware-sensitive; clearing `DMAMODE` before `DMAENAB` is explicitly avoided in several paths.
- `musb_g_giveback()` releases the controller lock for gadget callbacks, so callers must reselect endpoint registers and revalidate queue state afterwards.
- Shared FIFO endpoints require direction changes through TXCSR mode bits and are vulnerable to stale FIFO state.
- Fallback from failed DMA programming must correctly unmap buffers or CPU access can see stale data.
- High-bandwidth ISO and bulk split/combine handling depends on hardware capabilities and may reject descriptors or change `hb_mult`.

## Test/build signals
Compile coverage depends on `CONFIG_USB_MUSB_GADGET` or `CONFIG_USB_MUSB_DUAL_ROLE`, DMA options such as Inventra/CPPI/TUSB/UX500, and gadget core APIs. Useful runtime signals include `trace_musb_req_*` events, `musb_dbg()` logs, gadget enumeration, endpoint halt/wedge behavior, bulk/ISO transfer tests, disconnect/reset handling, and PM autosuspend/resume behavior.
