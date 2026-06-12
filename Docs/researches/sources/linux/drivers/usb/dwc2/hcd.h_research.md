# Research: sources/linux/drivers/usb/dwc2/hcd.h

## Purpose

`hcd.h` declares the DWC2 host-controller data model and host-mode API shared by the host core, scheduler, interrupt handling, and descriptor-DMA implementation. It defines the software representations for host channels, URB wrappers, queue heads, queue transfer descriptors, transaction type selection, transaction translator bookkeeping, frame arithmetic helpers, pipe helpers, and public host functions.

The header is the contract that lets DWC2 host code translate Linux USB requests into controller-specific channel programming while keeping queue management, interrupt handling, and descriptor-DMA code coordinated around the same structures.

## Important APIs and Data Structures

- `struct dwc2_host_chan` models one DWC2 hardware host channel. It stores endpoint address/direction/type/speed/max-packet data, PID, transfer buffer/DMA state, split-transaction fields, halt/error flags, descriptor-DMA fields, the owning `dwc2_qh`, and list nodes for free-channel and split-order lists.
- `struct dwc2_hcd_pipe_info` stores normalized endpoint metadata copied from a Linux URB pipe: device address, endpoint number, type, direction, max packet, and max-packet multiplier.
- `struct dwc2_hcd_iso_packet_desc` stores per-packet isochronous offset, requested length, actual length, and status for the DWC2 URB wrapper.
- `struct dwc2_hcd_urb` wraps a Linux `struct urb` for DWC2 internals. It tracks the owning QTD, transfer/setup buffers and DMA addresses, requested and actual lengths, status, errors, flags, interval, pipe metadata, and flexible isochronous descriptors.
- `enum dwc2_control_phase` identifies setup, data, and status phases for control transfers.
- `enum dwc2_transaction_type` tells the scheduler whether none, periodic, non-periodic, or all transaction classes should be queued.
- `struct dwc2_tt` stores DWC2 scheduling data attached to a Linux `usb_tt`, including a reference count and low/full-speed periodic bitmaps.
- `struct dwc2_hs_transfer_time` records high-speed bus schedule start and duration for periodic scheduling.
- `struct dwc2_qh` is the endpoint queue head. It stores endpoint static properties, scheduling intervals and bandwidth, next frame state, split/TT state, descriptor-DMA list and byte bookkeeping, QTD list, assigned channel, and timers.
- `struct dwc2_qtd` is the transfer descriptor created per URB. It stores control phase, in-process state, data toggle, split/isoc progress, error counters, descriptor-DMA counts, the associated `dwc2_hcd_urb`, owning QH, and list linkage.

Important declared functions include host lifecycle (`dwc2_hcd_init()`, `dwc2_hcd_remove()`, `dwc2_hcd_stop()`), interrupt entry (`dwc2_handle_hcd_intr()`), channel operations (`dwc2_hc_cleanup()`, `dwc2_hc_halt()`, `dwc2_hc_start_transfer_ddma()`), scheduler entry points (`dwc2_hcd_select_transactions()`, `dwc2_hcd_queue_transactions()`), queue helpers implemented elsewhere, descriptor-DMA helpers, data-toggle save, TT helpers, speed lookup, and completion (`dwc2_host_complete()`).

## Control Flow

The header itself has no runtime control flow, but it defines the state transitions used by the host implementation. A Linux URB is wrapped in `dwc2_hcd_urb`, placed in a `dwc2_qtd`, linked under an endpoint `dwc2_qh`, then assigned to a `dwc2_host_chan` when the scheduler selects it. The channel is programmed and queued; interrupt or completion code updates the QTD and wrapped URB; final completion returns the original URB to the USB core and frees the DWC2 wrapper.

Frame helpers define rollover-safe comparisons for frame-list indices and host frame numbers. These helpers are important because periodic scheduling compares time modulo `FRLISTEN_64_SIZE` or `HFNUM_MAX_FRNUM`, and ordinary integer comparison would fail across rollover.

Inline pipe helpers centralize access to normalized pipe fields, keeping `hcd.c`, queue code, and descriptor-DMA code independent of the Linux pipe encoding after URB wrapping. Debug helpers select bulk/control logging by default and expand periodic logging when `CONFIG_USB_DWC2_DEBUG_PERIODIC` is enabled.

## Dependencies

`hcd.h` depends on types and constants made available before or through DWC2 host compilation: Linux USB endpoint constants and URB/device types, DMA address types, list/timer/hrtimer types, `struct usb_hcd`, `struct usb_host_endpoint`, `struct usb_tt`, and DWC2 register bit definitions such as `TSIZ_*`, `HCSPLT_*`, `HCINTMSK`, `HPRT0`, `GINTSTS`, `GINTMSK`, `FRLISTEN_64_SIZE`, `HFNUM_MAX_FRNUM`, and descriptor-DMA limits.

It also depends on `struct dwc2_hsotg`, `struct dwc2_dma_desc`, and `enum dwc2_halt_status`, which are supplied by DWC2 core headers in normal include order. The file is included by `hcd.c` and `hcd_ddma.c`, and its prototypes refer to functions implemented in host core, host queue, host interrupt, and descriptor-DMA source files.

## Integration Points

- `hcd.c` consumes nearly every structure and many inline helpers for URB wrapping, host-channel setup, hub support, completion, and power-management integration.
- `hcd_ddma.c` uses QH/channel/QTD fields for descriptor-list allocation, frame-list programming, descriptor activation, completion scanning, and channel release.
- Queue-management code uses `struct dwc2_qh`, `struct dwc2_qtd`, scheduling fields, TT fields, and helper declarations to add, unlink, deactivate, and free endpoint schedules.
- Interrupt code uses channel halt status, channel interrupt fields, QTD/QH state, and completion/channel APIs declared here.
- Linux USB core integration is visible through `struct usb_hcd` conversion, endpoint `hcpriv`, TT `hcpriv`, URB flags, bandwidth helpers, and root-hub callback declarations.

## Risks

- Structure fields encode multiple ownership relationships: URB to `dwc2_hcd_urb`, QTD to QH, QH to channel, endpoint `hcpriv` to QH, and TT `hcpriv` to `dwc2_tt`. Incorrect lifetime handling can leave stale back-pointers.
- Several channel fields are bitfields sized to hardware register fields. Widening or assigning unchecked values can silently truncate device address, endpoint number, max packet, PID, or split parameters.
- Frame comparison helpers are modulo-specific. Using `dwc2_frame_idx_num_gt()` for full frame numbers or `dwc2_frame_num_gt()` for frame-list indices would give incorrect rollover behavior.
- `dwc2_hcd_qtd_unlink_and_free()` only deletes the list entry and frees the QTD; callers must have already handled URB completion or cancellation semantics.
- Descriptor-DMA fields in QH/channel are valid only when descriptor DMA is enabled and initialized. Mixed-mode fallback paths must not assume `desc_list` or `n_bytes` exists.
- Debug helper behavior changes under `CONFIG_USB_DWC2_DEBUG_PERIODIC`, which can affect logging volume and timing in sensitive interrupt paths.

## Test and Build Signals

Build signals include successful compilation of all DWC2 host files against this header across host DMA, non-DMA, descriptor-DMA, debug-periodic, and missed-SOF configurations. Since this file defines shared structures, compiler errors in any DWC2 host source are direct indicators of contract drift.

Runtime signals are indirect: URB enqueue/dequeue, endpoint disable/reset, periodic scheduling, descriptor-DMA transfers, split/TT scheduling, and interrupt completion all validate the structure layout and helper semantics. Tests or traces that exercise frame rollover, TT low-speed scheduling, control transfer phase changes, and isochronous descriptor completion are especially valuable for this header's contracts.
