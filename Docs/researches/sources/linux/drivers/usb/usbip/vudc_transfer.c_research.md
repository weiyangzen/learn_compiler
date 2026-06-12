# Research: sources/linux/drivers/usb/usbip/vudc_transfer.c

## Purpose
`vudc_transfer.c` emulates USB transfers between host-side USB/IP URBs and gadget-side queued `usb_request` objects. A timer models frame progression, handles endpoint-zero control requests, moves payload bytes, completes gadget requests, and queues USB/IP return PDUs.

## Important APIs/data structures
The main structures are `struct vudc`, `struct transfer_timer`, `struct urbp`, `struct urb`, `struct vep`, and `struct vrequest`. `get_frame_limit()` derives approximate per-frame bandwidth from gadget speed. `handle_control_request()` implements standard device and endpoint requests such as set address, set/clear feature, and get status. `transfer()` copies data between URB and request buffers and determines short-packet, overflow, and completion status. `v_init_timer()`, `v_start_timer()`, `v_kick_timer()`, and `v_stop_timer()` manage transfer-timer state.

## Control flow
The timer callback locks the UDC, computes the current frame budget, clears endpoint scheduling markers, and scans `udc->urb_queue`. It skips or returns unlinked URBs, blocks when the transfer timer is not running, rejects missing endpoints, throttles bulk endpoints by frame budget, handles endpoint-zero setup stages, and otherwise transfers data. Completed URBs are removed from the RX queue and placed on the TX queue as `RET_SUBMIT`; unlinked URBs produce `RET_UNLINK` and are freed. If URBs remain queued, the timer re-arms for the next frame; otherwise it moves to idle.

## Dependencies
This file depends on USB request semantics, gadget endpoint lists, URB fields, kernel timers, spinlocks, jiffies, and TX queue functions from `vudc_tx.c`. It borrows behavior from `dummy_hcd.c` for control and transfer emulation.

## Integration points
RX submit handling in `vudc_rx.c` appends `urbp` entries and kicks this timer. Gadget drivers feed endpoint request queues through the virtual UDC implementation. Completed host-side operations are passed to `vudc_tx.c` for USB/IP socket replies.

## Risks
The timer executes complex state transitions while dropping and reacquiring `udc->lock` for gadget callbacks and giveback, so queue mutation races must be carefully maintained. Isochronous transfers are explicitly unsupported and return `-EXDEV`. Frame budgeting is approximate, and endpoint-zero setup handling assumes stale requests are not a problem. Buffer-length mismatches can produce overflow statuses.

## Test/build signals
Build signals are successful linkage with virtual endpoint/request helpers and timer APIs. Runtime signals include successful standard control requests, correct byte movement for IN and OUT transfers, appropriate short-packet behavior, TX queue wakeups for completed URBs, idle/running/stopped timer transitions, and graceful handling of unlink and halted endpoint cases.
