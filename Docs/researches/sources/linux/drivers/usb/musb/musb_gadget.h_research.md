# Research: sources/linux/drivers/usb/musb/musb_gadget.h

## Purpose
`musb_gadget.h` defines the peripheral-side contract shared by MUSB core, EP0 handling, and normal gadget endpoint handling. It exposes gadget IRQ/lifecycle functions when gadget or dual-role support is enabled and provides no-op stubs for host-only builds.

## Important APIs/data structures
- Conditional externs: `musb_g_ep0_irq()`, `musb_g_tx()`, `musb_g_rx()`, `musb_g_reset()`, `musb_g_suspend()`, `musb_g_resume()`, `musb_g_wakeup()`, `musb_g_disconnect()`, `musb_gadget_cleanup()`, and `musb_gadget_setup()`.
- `enum buffer_map_state` tracks request DMA ownership: `UN_MAPPED`, `PRE_MAPPED`, and `MUSB_MAPPED`.
- `struct musb_request` embeds `struct usb_request`, list linkage, owning `musb_ep`, owning `musb`, direction, endpoint number, and DMA map state.
- `struct musb_ep` is the software endpoint object used by gadget code. It contains the Linux `usb_ep`, endpoint name, hardware endpoint pointer, current descriptor, packet size/type, DMA channel, request queue, wedge/stall support, busy marker, and high-bandwidth multiplier.
- `next_request()` returns the head `musb_request` from an endpoint queue.
- `to_musb_request()` and `to_musb_ep()` convert generic USB objects back to MUSB-private containers.

## Control flow
The header itself has no runtime flow, but it establishes how gadget code is compiled. If gadget support is enabled, core code can call the real handlers. If not, inline stubs return success or do nothing so common core code can compile in host-only configurations.

The endpoint queue model is also defined here: requests live on `musb_ep.req_list`; the head request is the active candidate; completion removes it through the implementation in `musb_gadget.c`. `busy` tells callbacks and restart paths that the lock may be dropped while the queue head must not be advanced.

## Dependencies
It includes `linux/list.h` and relies on types supplied before inclusion or by surrounding MUSB headers: `struct musb`, `struct musb_hw_ep`, `struct dma_channel`, `struct usb_ep`, `struct usb_request`, endpoint descriptors, and IRQ types.

## Integration points
`musb_core` includes this contract to dispatch peripheral interrupts and lifecycle transitions. `musb_gadget.c` implements the normal endpoint and UDC operations. `musb_gadget_ep0.c` implements `musb_g_ep0_irq` and the EP0 ops but reuses the request allocation/free and giveback functions declared here. Gadget class drivers see only the embedded `usb_ep`/`usb_request` APIs.

## Risks
- The stub functions return success in non-gadget builds, so code must rely on configuration and role checks elsewhere to avoid assuming gadget functionality exists.
- `struct musb_ep` mixes mostly immutable endpoint configuration with mutable queue and hardware state; callers must respect locking around mutable fields.
- `map_state` correctness is necessary to avoid double unmapping or missing DMA synchronization.
- Shared FIFO direction and `busy` semantics are subtle and are enforced in implementation rather than by type system.

## Test/build signals
Build coverage comes from host-only, gadget-only, and dual-role configurations. ABI-style signals are whether `musb_gadget.c` and `musb_gadget_ep0.c` compile against these declarations, whether no-op stubs satisfy host-only builds, and whether gadget endpoint queue operations maintain `req_list` head semantics during transfer tests.
