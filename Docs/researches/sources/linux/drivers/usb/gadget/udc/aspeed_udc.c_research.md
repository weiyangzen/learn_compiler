# Research: sources/linux/drivers/usb/gadget/udc/aspeed_udc.c

## Purpose

This file implements a standalone Aspeed AST2600 USB device controller driver. It exposes one control endpoint and four programmable endpoints to the Linux USB gadget framework, manages endpoint queues, supports single-stage and descriptor-mode DMA for endpoint transfers, handles EP0 setup and status phases, processes controller interrupts, controls pullup and remote wakeup, and registers as a platform UDC.

## Important APIs and Data Structures

- `struct ast_udc_dev` stores platform resources, MMIO base, IRQ, clock, EP0 DMA buffer, endpoint array, gadget object, gadget driver, setup request pointer, suspend state, descriptor-mode flag, and wakeup flags.
- `struct ast_udc_ep` embeds `struct usb_ep` and stores request queue, endpoint registers, coherent buffers, endpoint descriptor, DMA descriptor ring, write pointer, chunk size, direction, stopped state, and descriptor-mode state.
- `struct ast_udc_request` wraps `struct usb_request` with queue linkage, mapped state, DMA length accounting, and saved descriptor write pointer.
- `ast_udc_ep_ops` implements endpoint enable, disable, allocate/free request, queue, dequeue, and halt.
- `ast_udc_ops` implements gadget get-frame, wakeup, pullup, UDC start, and UDC stop.
- `ast_udc_isr()` is the main interrupt handler for bus reset, suspend, resume, EP0 events, and endpoint pool ACK events.

## Control Flow

Probe allocates `struct ast_udc_dev`, maps registers, enables the clock, reads maximum speed policy, allocates a coherent memory block for EP0 and endpoint DMA resources, initializes endpoint lists and endpoint structures, initializes hardware, requests the IRQ, and registers the gadget UDC. Hardware initialization enables the PHY, resets the controller, selects long descriptor mode when using 256 descriptors, masks and acknowledges interrupts, enables bus and EP0 interrupts, enables endpoint ACK interrupts, and clears EP0 control.

Endpoint enable validates descriptor fields, device state, max packet size, direction, and type. It programs endpoint configuration, resets DMA state, selects descriptor mode only for IN endpoints when descriptor DMA is enabled, initializes descriptor base and long mode, clears data toggle, and enables the endpoint. Queueing validates requests, appends them, initializes request progress, DMA maps through the gadget core, handles EP0 specially, and kicks EPn hardware when the queue was idle.

For EP0, `ast_udc_ep0_handle_setup()` reads the setup packet, nukes stale EP0 requests, sets direction, handles selected standard requests locally (`SET_ADDRESS`, `GET_STATUS`), delegates most requests to the gadget driver's setup callback, and stalls on failure. EP0 IN and OUT ACK helpers advance queued control data and handle status phases.

For EPn single-stage DMA, `ast_udc_epn_kick()` programs buffer address and transfer size. `ast_udc_epn_handle()` reads completed length, advances actual bytes, completes on full request or short packet, and starts the next request or chunk. Descriptor mode uses `ast_dma_descriptor_setup()` and `ast_udc_epn_kick_desc()` to fill descriptors up to the ring capacity, then `ast_udc_epn_handle_desc()` checks DMA idle state and equal read/write pointers, totals descriptor lengths since the saved write pointer, completes or continues the request, and queues more descriptors when needed.

The main ISR acknowledges controller interrupts first, then handles reset, suspend, resume, EP0 IN/OUT/setup events, and endpoint pool ACK events. Gadget driver callbacks are invoked with the spinlock dropped.

## Dependencies

The file uses Linux platform, clock, DMA, interrupt, USB chapter 9, and USB gadget APIs. It is self-contained for hardware register definitions rather than sharing `aspeed-vhub/vhub.h`. It depends on the gadget core for DMA mapping, request completion, endpoint registration, UDC registration, and gadget driver callbacks.

## Integration Points

The platform match table binds `aspeed,ast2600-udc`. The driver registers `gadget.name = "aspeed-udc"` with `usb_add_gadget_udc()`. Gadget functions interact with endpoint operations through the USB gadget API. The hardware interrupt line enters `ast_udc_isr()`. Remote wakeup is exposed through `gadget->ops->wakeup`, pullup through `gadget->ops->pullup`, and reset/suspend/resume callbacks are forwarded to the active gadget driver.

## Risks

Descriptor mode is limited and assumes endpoint DMA state becomes idle with read and write pointers equal before completion accounting. Request dequeue contains a fragile pattern: if the requested entry is not found, the post-loop `req` variable can be unsafe because list iteration state is not guaranteed to identify a valid nonmatching request. EP0 queueing requires 4-byte DMA alignment and reports `-ESHUTDOWN` if violated. `ast_udc_ep_set_halt()` reads `AST_UDC_EP_CONFIG` through the root register accessor for EPn before writing through the endpoint accessor, which deserves review because EPn config is endpoint-local.

The remove path explicitly warns that removal while a gadget driver is still bound is broken. DMA descriptor length accounting uses `u16 total_len` in descriptor completion, so very large descriptor totals should be reviewed against maximum transfer sizing. Several debug casts print pointers and DMA addresses through `u32`, which is harmless for logging on expected SoCs but not a general 64-bit-safe pattern.

## Test and Build Signals

Build signals include successful compilation as a platform UDC for AST2600 and no missing gadget operation fields. Runtime signals include gadget registration, host enumeration, correct `GET_STATUS` and `SET_ADDRESS` behavior, EP0 setup delegation to a gadget function, bulk/interrupt/iso endpoint enable and transfer completion, descriptor-mode IN transfers larger than one descriptor, bus reset/suspend/resume callback delivery, pullup connect/disconnect behavior, and clean unload when no gadget driver is bound.
