# Research: sources/linux/drivers/usb/musb/musb_host.c

## Purpose
`musb_host.c` implements the MUSB host-controller driver logic used by usbcore. It maps URBs and host endpoint queues onto the limited MUSB hardware endpoints, programs control/bulk/interrupt/ISO transfers, handles host TX/RX/EP0 interrupts, manages DMA/PIO fallback, and registers the `hc_driver`.

## Important APIs/data structures
- Exports `hcd_to_musb()`, `musb_h_ep0_irq()`, `musb_host_tx()`, `musb_host_rx()`, `musb_host_alloc()`, `musb_host_setup()`, `musb_host_cleanup()`, `musb_host_free()`, `musb_host_resume_root_hub()`, and `musb_host_poke_root_hub()`.
- `struct musb_qh` from `musb_host.h` is the host queue head stored in `usb_host_endpoint.hcpriv`.
- `musb_hc_driver` supplies usbcore hooks: start/stop, frame number, URB enqueue/dequeue, endpoint disable, DMA map/unmap hooks, hub control/status, and bus suspend/resume.
- Hardware endpoints store `in_qh`, `out_qh`, TX/RX DMA channels, and reinit flags that coordinate active scheduling.
- `struct musb_temp_buffer` supports 4-byte DMA alignment for RTL 1.8 and later.

## Control flow
URB submission enters `musb_urb_enqueue()`. It verifies host role, links the URB to usbcore endpoint state, reuses an existing `musb_qh` if present, or allocates and initializes a new one with maxpacket, transfer type, speed/type register values, interval, hub/TT address fields, and high-bandwidth validation. `musb_schedule()` chooses the hardware endpoint: EP0 for control, reserved bulk endpoint when no periodic slot is available, or the smallest fitting free endpoint for periodic traffic.

`musb_start_urb()` initializes per-URB queue-head offsets and stages, selects SETUP/ISO/default buffer data, associates the QH with the hardware endpoint, and calls `musb_ep_program()`. `musb_ep_program()` is the central endpoint programmer. OUT/TX transfers set TX mode, address/hub registers, type/interval/maxpacket registers, optionally program DMA with `musb_tx_dma_program()`, otherwise load FIFO data. IN/RX transfers call `musb_rx_reinit()` when needed, program address/type/interval/maxpacket, and arm `REQPKT`, optionally with DMA.

Host EP0 control flow is handled by `musb_h_ep0_irq()` and `musb_h_ep0_continue()`. The setup packet is sent first, control IN/OUT data stages loop until short packet or buffer completion, then a status stage is issued. Stalls, errors, and NAK timeouts abort or retry using CSR0-specific sequences.

Non-control TX completion enters `musb_host_tx()`. It checks stall/error/NAK timeout, rotates multiplexed bulk queues on NAK fairness paths, accounts DMA or PIO segment length, advances ISO descriptors, sends ZLPs when required, starts the next segment, or completes the URB through `musb_advance_schedule()`. Non-control RX completion enters `musb_host_rx()`, handles stall/error/NAK/data-error conditions, manages DMA completion and fallback, PIO FIFO unload through `musb_host_packet_rx()`, scatterlist iteration, short-read status, and schedule advancement.

Completion uses `musb_advance_schedule()`: save toggles for bulk/interrupt, give the URB back to usbcore with the lock dropped, release DMA channels and QHs when endpoint queues empty, rotate multiplexed queues, and start the next URB if the QH remains ready. Dequeue and endpoint disable abort active DMA/FIFO state through `musb_cleanup_urb()` and give back queued URBs.

## Dependencies
This file depends on Linux HCD/URB APIs, scatterlist iterators, DMA mapping, MUSB core state, register definitions, platform register I/O, DMA controller operations, and root-hub callbacks implemented in `musb_virthub.c`.

## Integration points
Usbcore enters through `musb_hc_driver`. The generic MUSB interrupt handler dispatches host endpoint interrupts to `musb_h_ep0_irq()`, `musb_host_tx()`, and `musb_host_rx()`. Platform glue provides ISR wiring, DMA controller creation, endpoint offsets, FIFO I/O, VBUS/root reset hooks, and PHY role control. The virtual hub functions provide root hub requests.

## Risks
- Scheduling is intentionally simple and can be unfair without NAK timeout rotation; comments flag incomplete periodic scheduling.
- DMA mode transitions are controller-specific and must preserve `DMAENAB`/`DMAMODE` ordering.
- Giveback drops `musb->lock`, so QH pointers must be reacquired and may have been freed.
- Scatterlist PIO temporarily mutates `urb->transfer_buffer`, requiring careful restoration.
- 4-byte DMA alignment workarounds only apply to newer hardware revisions and can hide DMA bugs if temp-buffer copyback is wrong.
- Error paths for concurrent stall/unlink and DMA completion are explicitly noted as fragile.

## Test/build signals
Compile coverage depends on `CONFIG_USB_MUSB_HOST` or dual-role plus DMA options. Runtime signals include usbcore enumeration, usbtest control/bulk/interrupt/ISO cases, endpoint unlink stress, DMA and PIO transfers, bulk NAK fairness, suspend/resume, root hub power/reset requests, and tracepoints `trace_musb_urb_*`.
