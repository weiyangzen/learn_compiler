# Research: sources/linux/drivers/usb/host/uhci-q.c

## Purpose
`uhci-q.c` implements UHCI schedule and URB queue management. It allocates and links TDs/QHs, builds transfer descriptor chains for control, bulk, interrupt, and isochronous URBs, performs periodic bandwidth accounting, manages full-speed bandwidth reclamation, scans completed hardware work, unlinks/cancels URBs, fixes data toggles, and gives URBs back to usbcore.

## Important APIs and Data Structures
- TD/QH allocation helpers `uhci_alloc_td()`, `uhci_free_td()`, `uhci_alloc_qh()`, and `uhci_free_qh()` use DMA pools created by `uhci-hcd.c`.
- Frame-list helpers insert/remove isochronous TDs directly in the 1024-entry frame list.
- QH link helpers `link_iso()`, `link_interrupt()`, `link_async()`, `uhci_activate_qh()`, `uhci_unlink_qh()`, and `uhci_make_qh_idle()` maintain hardware and software schedule lists.
- Bandwidth helpers `uhci_check_bandwidth()`, `uhci_reserve_bandwidth()`, and `uhci_release_bandwidth()` maintain `uhci->load[]`, `total_load`, and usbcore bandwidth counters.
- Submit helpers handle each pipe type: `uhci_submit_control()`, `uhci_submit_bulk()`, `uhci_submit_interrupt()`, and `uhci_submit_isochronous()`.
- Completion helpers include `uhci_result_common()`, `uhci_result_isochronous()`, `uhci_scan_qh()`, `uhci_advance_check()`, and `uhci_scan_schedule()`.
- Public HCD callbacks are `uhci_urb_enqueue()` and `uhci_urb_dequeue()`.

## Control Flow
Enqueue links the URB to usbcore, allocates `urb_priv`, allocates or reuses an endpoint QH, builds TDs according to endpoint type, appends the URB to the QH queue, and activates the QH if it was idle and not stopped. Control transfers build setup, data, status, and dummy TDs. Bulk and interrupt transfers build packet TDs across either the linear transfer DMA or mapped scatterlist and optionally add zero packets. Interrupt and isochronous transfers reserve periodic bandwidth and select phase/period. Isochronous TDs are inserted directly into future frame-list slots.

Dequeue checks usbcore unlink state, removes isochronous TDs from the frame list immediately when applicable, and unlinks the QH. Schedule scanning is serialized by `scan_in_progress`, updates the expanded frame number, iterates skeleton queues, checks whether QHs advanced, processes completed TDs, handles short transfer fixups or errors, gives back finished URBs outside the lock, and reactivates remaining work. It also manages FSBR expiration and IOC forcing for unlink completion.

## Dependencies
This file depends on definitions and state from `uhci-hcd.h`, DMA pools and frame list allocated in `uhci-hcd.c`, usbcore URB/endpoint helpers, the global `uhci_up_cachep`, optional debug state, and the common root-hub timer for forced interrupts when stopped. It is textually included into `uhci-hcd.c`.

## Integration Points
All UHCI bus variants install `uhci_urb_enqueue()` and `uhci_urb_dequeue()` in their `hc_driver`. `uhci_irq()`, hub polling, stop, and suspend paths call `uhci_scan_schedule()` to progress completions and unlinks. Endpoint disable in `uhci-hcd.c` waits for QHs to reach `QH_STATE_IDLE`, which this file signals through `uhci_make_qh_idle()` and `waitqh`.

## Risks
Hardware and software schedule links must be updated with memory barriers in the correct order. Short transfers require careful TD removal and data-toggle correction for queued URBs. Isochronous scheduling can fail if requested too far in the future or if the driver falls behind. FSBR handling relies on timeout heuristics and forced IOC bits. The code contains a workaround for early Intel controllers whose QH element pointer can get stuck on completed TDs. Many operations assume the UHCI lock is held.

## Test and Build Signals
Build coverage comes through every UHCI configuration. Runtime signals include successful enumeration using control transfers, stable bulk I/O, periodic keyboard/mouse interrupt traffic, isochronous scheduling when used, no QH/TD list warnings on free, bandwidth accounting sanity, and no stuck queues after `QH_WAIT_TIMEOUT` except where the Intel workaround advances them.
