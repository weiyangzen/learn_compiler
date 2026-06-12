# Research: sources/linux/drivers/usb/gadget/udc/aspeed-vhub/ep0.c

## Purpose

`ep0.c` implements endpoint-zero control transfer handling for both the Aspeed virtual hub itself and each downstream gadget device. It parses setup packets, handles standard replies, queues gadget-driver EP0 requests, and advances EP0 data/status/stall state.

## Important APIs and Data Structures

The key object is `struct ast_vhub_ep` with its `ep0` substate: control/status register pointer, setup register pointer, direction, state, internal request, and EP0 DMA buffer. `ast_vhub_ep0_ops` exposes queue, dequeue, alloc_request, and free_request. Helper return codes include `std_req_complete`, `std_req_stall`, `std_req_driver`, and `std_req_data`.

## Control Flow

`ast_vhub_ep0_handle_setup()` copies the setup packet from MMIO, resets bad prior state, selects data direction, handles hub standard/class requests or device standard requests, delegates remaining device requests to the gadget driver's `setup()`, and otherwise stalls or sends a zero-length status. `ast_vhub_ep0_queue()` accepts a single request during data phase, initializes progress, and starts IN send, OUT receive, or zero-length completion. ACK interrupts call `ast_vhub_ep0_handle_ack()`, which validates state/direction, sends or receives chunks, completes requests, or returns to token state. `ast_vhub_reset_ep0()` nukes requests and resets token state.

## Dependencies

It depends on USB gadget core request semantics, local vHub register definitions, DMA buffer workaround helpers, hub/device standard request handlers, and shared request completion from `core.c`.

## Integration Points

Top-level and per-device IRQ handlers call setup and ACK handlers. Gadget drivers interact through EP0 `usb_ep_ops`. Device standard request handling comes from `dev.c`; hub request handling comes from `hub.c`.

## Risks

EP0 only supports one queued request, and wrong state transitions lead to stalls. Hardware may report short OUT lengths incorrectly, so the receive path substitutes expected length in one case. Internal replies use the shared EP0 buffer and bypass user completion. Lock dropping around driver setup and queue callbacks must preserve state.

## Test and Build Signals

Tests should cover enumeration, SET_ADDRESS, GET_STATUS, SET/CLEAR_FEATURE, control-IN multi-packet replies with ZLP policy, control-OUT data, stalls, dequeue during data phase, hub EP0 requests, and reset while a request is pending.
