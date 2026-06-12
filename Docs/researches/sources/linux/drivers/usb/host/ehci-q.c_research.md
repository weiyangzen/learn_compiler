# Research: sources/linux/drivers/usb/host/ehci-q.c

## Purpose
`ehci-q.c` implements the EHCI queue-head and queue transfer descriptor core for control, bulk, and interrupt transfers. It constructs QTD chains from URBs, creates/reuses QHs per endpoint, submits asynchronous traffic, supports interrupt-QH completion shared with the periodic scheduler, processes completions and error status, handles TT buffer cleanup, and performs conservative asynchronous QH unlink cycles for hardware errata.

## Important APIs/Data Structures
- `struct ehci_qtd`, `struct ehci_qh`, and `struct ehci_qh_hw` are defined in `ehci.h` and manipulated here.
- `qtd_fill()` populates hardware QTD buffer pointers and tokens while respecting 4 KiB pages and max packet boundaries.
- `qh_urb_transaction()` converts URBs into QTD lists, including control SETUP/DATA/STATUS stages, scatter-gather buffers, short-read alt-next policy, zero-packet OUT termination, and IOC marking.
- `qh_make()` initializes endpoint/device QH fields, TT routing, speeds, maxpacket, interrupt scheduling metadata, and toggle policy.
- `qh_append_tds()` uses the EHCI dummy-QTD swap pattern to append new TDs safely to a live queue.
- `submit_async()`, `qh_link_async()`, `scan_async()`, `start_unlink_async()`, `end_unlink_async()`, and `unlink_empty_async()` implement async schedule lifecycle.
- `qh_completions()` processes deactivated QTDs, reports URBs, handles retries, short reads, HALT/error bits, and tells callers when a QH must be unlinked.

## Control Flow
For control/bulk URBs, `qh_urb_transaction()` first builds a detached QTD list. `submit_async()` locks `ehci->lock`, links the URB to the endpoint, creates or reuses the endpoint QH via `qh_append_tds()`, then links idle QHs onto the async schedule with `qh_link_async()`. The async schedule is enabled through `enable_async()`, which coordinates with `ehci_poll_ASS()` and the I/O watchdog. During interrupt handling or watchdog work, `scan_async()` walks linked QHs, calls `qh_completions()`, and starts unlink cycles for halted, short-read, dummy-overlay, or empty QHs. Async unlink first removes the QH from the software/hardware ring, requests IAAD, uses `EHCI_HRTIMER_IAA_WATCHDOG` and possibly `EHCI_HRTIMER_ACTIVE_UNLINK`, then returns the QH to idle and relinks it if more TDs remain.

## Dependencies
This file depends on `ehci.h` descriptor definitions, EHCI register helpers, hrtimer event helpers from `ehci-timer.c`, periodic scheduling functions in `ehci-sched.c` for interrupt QHs, USB core URB/endpoint APIs, DMA pool allocation helpers supplied by the EHCI core, TT buffer clearing through hub APIs, and architecture memory barriers.

## Integration Points
The async queue is rooted at `ehci->async`; endpoint private data points at QHs through `urb->ep->hcpriv`; URB private data points at the QH after submission. Interrupt QHs share the QH/QTD machinery but are scheduled by `ehci-sched.c`. `ehci_clear_tt_buffer_complete()` is exported through the HCD callback table to let hub code resume a QH after TT cleanup. Timer callbacks call `end_unlink_async()` and `unlink_empty_async()`.

## Risks
QH overlay updates are race-prone: the code avoids refreshing linked QHs because hardware may read inconsistent QH fields. The dummy-QTD append algorithm relies on memory barriers and precise dummy ownership. Hardware errata drive complex unlink behavior: two IAA cycles, active-QH stabilization, Synopsys async-next repair, AMD/ATI dummy QH workarounds, and lost-IAA watchdogs. TT buffer clearing is deliberately skipped for STALLs because some hubs malfunction. Completion callbacks can dequeue URBs while `qh_completions()` runs, so rescan logic and `qh_scan_next` maintenance are critical.

## Test/Build Signals
Build signals include EHCI HCD core compilation with queue functions included by `ehci-hcd.c`. Runtime test signals include stable control/bulk enumeration, scatter-gather bulk I/O, short-read behavior with and without `URB_SHORT_NOT_OK`, endpoint halt recovery, TT low/full-speed transfers through high-speed hubs, async schedule enable/disable transitions, no lost-IAA stalls, and successful operation on AMD/ATI/NVIDIA/Synopsys quirk hardware.
