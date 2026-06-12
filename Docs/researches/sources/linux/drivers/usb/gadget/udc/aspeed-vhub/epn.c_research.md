# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/epn.c

## Purpose

This file implements generic non-control endpoint management for the Aspeed virtual hub gadget controller. It allocates endpoint-pool entries to downstream virtual devices, configures hardware endpoint registers from USB endpoint descriptors, queues and dequeues gadget requests, drives single-stage DMA or descriptor-ring DMA, handles endpoint ACK interrupts, and applies halt or wedge state.

## Important APIs and Data Structures

- `ast_vhub_alloc_epn()` reserves a free endpoint from `vhub->epns`, attaches it to an `ast_vhub_dev`, allocates a coherent bounce/descriptor buffer, and publishes it on the gadget endpoint list.
- `ast_vhub_epn_ops` provides the `usb_ep_ops` implementation: enable, disable, dispose, queue, dequeue, halt, wedge, allocate request, and free request.
- `ast_vhub_epn_queue()` validates a `usb_request`, maps it for DMA when safe, initializes `ast_vhub_req` progress fields, appends it to `ep->queue`, and kicks hardware when the queue was idle.
- `ast_vhub_epn_kick()` handles single-stage DMA, including bounce-buffer copies for unaligned or unsafe transfers.
- `ast_vhub_epn_kick_desc()` populates `struct ast_vhub_desc` entries for IN descriptor mode.
- `ast_vhub_epn_ack_irq()` dispatches to single-stage or descriptor-mode completion handling.
- `ast_vhub_update_epn_stall()` translates logical `stalled` and `wedged` flags into `VHUB_EP_CFG_STALL_CTRL`.

The file relies on `struct ast_vhub_ep` and `struct ast_vhub_req` from `vhub.h`. The EPn union fields carry the hardware register base, global endpoint index, descriptor ring pointers, DMA configuration, direction, ISO status, stall state, and enable state.

## Control Flow

Endpoint lifetime starts in `ast_vhub_alloc_epn()`, which finds an unused global endpoint, initializes software state, creates a name such as `ep3`, points `ep->epn.regs` at the endpoint register block, allocates coherent memory, and adds the endpoint to the device gadget endpoint list. The gadget function later calls `ast_vhub_epn_enable()`, which validates descriptor type, endpoint number, device state, direction, max packet size, and transfer type. It resets the hardware endpoint, chooses descriptor mode for IN endpoints with descriptors available, programs endpoint configuration, configures DMA mode, clears data toggle, enables ACK IRQs, and marks the endpoint enabled.

Request submission flows through `ast_vhub_epn_queue()`. The request is DMA mapped when descriptor mode is in use, or when single-stage DMA alignment and OUT length constraints are satisfied. Otherwise `u_req->dma` is cleared so the endpoint bounce buffer is used. The first queued request is kicked immediately. Single-stage kicks program either the request DMA address plus actual offset or the endpoint bounce buffer, then write transfer size and `VHUB_EP_DMA_SINGLE_KICK`. Descriptor-mode kicks fill ring descriptors up to the available space and update the CPU write pointer.

ACK interrupts call `ast_vhub_epn_ack_irq()`. Single-stage handling reads the DMA status, rejects races where the read pointer is nonzero, copies OUT data back from the bounce buffer if necessary, advances `req->req.actual`, completes on short packet or last descriptor, and starts the next chunk or request. Descriptor handling reads the status register twice as a hardware race workaround, walks completed descriptors from `d_last` to hardware `RPTR`, advances request actual byte count, completes when the request's recorded `last_desc` is consumed, and then kicks more descriptors if a request remains.

Disable and dequeue paths stop active DMA through `ast_vhub_stop_active_req()`. Dequeue completes the target request with `-ECONNRESET`; disable clears the endpoint config, disables its ACK interrupt, completes all pending requests with `-ESHUTDOWN`, and clears the descriptor association.

## Dependencies

This file depends on Linux USB gadget APIs (`struct usb_ep`, `struct usb_request`, request DMA mapping helpers), platform device DMA allocation, MMIO accessors, lists, spinlocks, and endpoint/register definitions from `vhub.h`. Request completion, request allocation, queue nuking, and EP0/device interactions are external helpers declared in `vhub.h`, notably `ast_vhub_done()`, `ast_vhub_nuke()`, `ast_vhub_alloc_request()`, and `ast_vhub_free_request()`.

## Integration Points

EPn endpoints are allocated for downstream `ast_vhub_dev` instances and exposed to gadget functions through the gadget core endpoint list. Hardware interrupts are routed by the vHub core to `ast_vhub_epn_ack_irq()`. Port reset, suspend, and resume behavior from `hub.c` and device handling code can indirectly affect enabled state and queued transfers. The stall and wedge APIs are used by standard endpoint requests and gadget drivers.

## Risks

DMA safety is subtle. Single-stage OUT DMA is only used for aligned buffers with packet-multiple lengths because the controller can overrun short host packets; other cases depend on the coherent bounce buffer. Descriptor mode is only implemented for IN endpoints and assumes at most one request is represented in the ring at a time. `ast_vhub_stop_active_req()` comments note that more complex descriptor removal would be needed if future code allowed non-head requests in the ring. Hardware race workarounds and the `vhub_dma_workaround()` ordering requirement are essential for descriptor correctness.

Other risks include incorrect `last_desc` handling around zero-length packets, short packets, and max-packet multiples; stale endpoint state after dispose if allocation partly fails; and concurrency around `ast_vhub_done()`, which drops and reacquires the vHub lock.

## Test and Build Signals

Build signals include successful compilation of the Aspeed vHub UDC driver with the declarations in `vhub.h`, no missing `usb_ep_ops` fields, and no sparse or compiler warnings around DMA address casts. Runtime signals include enumeration of downstream gadget functions, successful bulk/interrupt/iso endpoint enable and disable cycles, request completion byte counts matching host transfers, correct zero-length packet behavior, `set_halt` returning `-EAGAIN` for busy IN endpoints, and absence of timeout warnings from `ast_vhub_stop_active_req()`.
