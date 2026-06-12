# Research: sources/linux/drivers/usb/cdns3/cdnsp-ring.c

## Purpose
This file implements CDNSP ring mechanics, event handling, request completion, cancellation, doorbells, transfer TRB queueing, and command TRB queueing. It is the runtime engine that translates USB gadget requests into TRBs and translates controller event TRBs back into request status, port state changes, and command completion.

## Important APIs/Data Structures
Exported functions include `cdnsp_trb_virt_to_dma()`, `cdnsp_last_trb_on_seg()`, `cdnsp_last_trb_on_ring()`, `cdnsp_inc_deq()`, `cdnsp_ring_cmd_db()`, `cdnsp_ring_doorbell_for_active_rings()`, `cdnsp_remove_request()`, `cdnsp_thread_irq_handler()`, `cdnsp_irq_handler()`, `cdnsp_queue_bulk_tx()`, `cdnsp_queue_ctrl_tx()`, `cdnsp_cmd_stop_ep()`, `cdnsp_queue_isoc_tx()`, command queue helpers, `cdnsp_queue_new_dequeue_state()`, and `cdnsp_force_header_wakeup()`. It operates on `cdnsp_ring`, `cdnsp_segment`, `cdnsp_td`, `cdnsp_request`, `cdnsp_ep`, `cdnsp_transfer_event`, and `cdnsp_dequeue_state`.

## Control Flow
Request queueing prepares a transfer ring, appends a TD to the ring TD list, emits one or more TRBs, then gives ownership of the first TRB and rings the endpoint doorbell. Event IRQ top half validates and acknowledges controller interrupt state, then wakes the threaded handler. The threaded handler consumes owned event TRBs, dispatching command completions, port status changes, transfer events, setup events, NRDY events, and controller errors. Transfer events locate the endpoint/stream ring, match the event DMA to the current TD, compute actual length/status by endpoint type, advance ring dequeue pointers, unmap bounce buffers, and give requests back.

## Dependencies
The file depends on Linux scatterlist, DMA mapping, delay, slab, IRQ APIs, local tracing, and `cdnsp-gadget.h`. It calls gadget lifecycle functions for reset/suspend/resume/disconnect, EP0 setup analysis, command-completion waiting, endpoint context access, and ERST dequeue updates.

## Integration Points
`cdnsp_ep_enqueue()` delegates control, bulk/interrupt, and isochronous requests into this file. IRQ registration in gadget init points at `cdnsp_irq_handler()` and `cdnsp_thread_irq_handler()`. Endpoint halt/dequeue paths use stop-endpoint, set-dequeue, no-op conversion, and active-ring doorbell restart logic. Port events drive gadget USB state transitions.

## Risks
Ring cycle-state and link-TRB handling are correctness-critical. Cancellation must distinguish TDs already being processed from queued TDs that can become no-ops. Stream doorbells are limited and require NRDY/PRIME handling. Bounce-buffer alignment must not corrupt scatter-gather data. Event invalidation during endpoint disable avoids stale completions but can hide bugs if used incorrectly.

## Test/Build Signals
Build signals include successful references to TRB macros and exported prototypes. Runtime signals include stable high-volume transfers, short packet handling, request cancellation, endpoint halt/reset, stream-capable bulk traffic, isochronous missed-service recovery, port reset/connect/disconnect handling, and absence of command timeout or event ring full errors.
