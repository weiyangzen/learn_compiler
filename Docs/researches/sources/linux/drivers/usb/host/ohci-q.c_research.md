# Research: sources/linux/drivers/usb/host/ohci-q.c

## Purpose
`ohci-q.c` implements the OHCI software queue engine: endpoint descriptor scheduling, transfer descriptor creation, done-list processing, URB completion, unlink handling, periodic bandwidth accounting, and recovery for TDs not reported by hardware.

## Important APIs/data structures
- Internal helpers include `ed_get()`, `ed_schedule()`, `start_ed_unlink()`, `td_submit_urb()`, `update_done_list()`, `finish_unlinks()`, `process_done_list()`, and `ohci_work()`.
- Uses `struct ed`, `struct td`, `urb_priv_t`, `ohci->periodic[]`, `ohci->pending`, `ohci->ed_rm_list`, `ohci->dl_start/dl_end`, and `ohci->eds_in_use`.
- `balance()` chooses periodic branches and enforces USB 1.1 frame load limits.
- `td_done()` translates OHCI condition codes through `cc_to_error[]`.

## Control flow
URB enqueue in `ohci-hcd.c` obtains/initializes an ED, schedules it if idle, allocates TDs, and calls `td_submit_urb()`. That function builds TDs for bulk, interrupt, control, or isochronous transfers, links them behind the ED dummy TD, hashes them by DMA address, and starts the relevant hardware list. Hardware done-head writeback triggers `update_done_list()`, which reverses/normalizes the hardware done queue into the software done list. `ohci_work()` serializes completion and unlink handling, calling `process_done_list()` and `finish_unlinks()` until stable. URBs are returned by `finish_urb()`, which temporarily drops the lock around `usb_hcd_giveback_urb()`.

## Dependencies
Depends on OHCI descriptor definitions, memory helpers from `ohci-mem.c`, endian helpers, USB core URB/endpoint APIs, scatter-gather DMA metadata, HCD bandwidth counters, and quirk helpers for AMD/ZFMicro behavior.

## Integration points
Called by generic HCD URB callbacks, interrupt handling, endpoint disable, watchdog, suspend/resume, and restart paths. It updates hardware list registers and HCCA interrupt table directly, so it is the bridge between usbcore URBs and controller DMA state.

## Risks
This is the most race-sensitive shared OHCI file. ED unlink completion depends on frame timing and hardware visibility. Done-list handling must handle halted EDs, short packets, isochronous lateness, and controller bugs that lose writebacks. `finish_urb()` lock dropping allows completion callbacks to enqueue/unlink more URBs, requiring the restart logic in `ohci_work()`. Periodic load accounting must stay balanced on link/unlink.

## Test/build signals
Runtime coverage should include control enumeration, large bulk and scatter-gather transfers, interrupt endpoints, isochronous ASAP and late scheduling, URB dequeue, endpoint disable, halted transfers, short reads with and without `URB_SHORT_NOT_OK`, and suspend/resume with queued work. Watch for TD hash errors, ED leak logs, bandwidth counter imbalance, and stuck unlink timeouts.
