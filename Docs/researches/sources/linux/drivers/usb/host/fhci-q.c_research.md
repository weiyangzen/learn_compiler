# Research: sources/linux/drivers/usb/host/fhci-q.c

## Purpose
`fhci-q.c` implements FHCI's software queue operations and URB completion accounting. It maps FHCI TD status bits to Linux errno values, moves TDs among endpoint queues, current frame queues, and done queues, updates URB lengths/statuses, recycles completed resources, and handles deferred URB deletion from ED queues.

## Important APIs/Data Structures
- `status_to_error()` translates FHCI `USB_TD_*` status bits into USB-core errno values.
- `fhci_add_tds_to_ed()`, `fhci_remove_td_from_ed()`, `fhci_move_td_from_ed_to_done_list()`, and `fhci_del_ed_list()` manipulate per-ED TD queues.
- `fhci_add_td_to_frame()`, `fhci_remove_td_from_frame()`, and `fhci_peek_td_from_frame()` manipulate the active frame's `tds_list`.
- `fhci_remove_td_from_done_list()` drains the controller done list.
- `fhci_done_td()` updates URB accounting from a completed TD.
- `fhci_urb_complete_free()` unlinks an URB from the USB core, releases FHCI resources, and calls `usb_hcd_giveback_urb()`.

## Control Flow
TDs are first appended to an ED through `fhci_add_tds_to_ed()`, with `ed->td_head` initialized to the first queued TD. The scheduler moves TDs to the active frame list before hardware submission. On transaction confirmation, `fhci_move_td_from_ed_to_done_list()` removes the ED head, updates the ED's head and toggle carry, appends the TD to `hc_list->done_list`, and schedules completion through the transfer-confirm callback when IOC is set.

The done tasklet repeatedly removes TDs from the done list and calls `fhci_done_td()`. Isochronous completions update per-frame descriptors; non-iso completions update aggregate URB status/length, honor short-transfer policy, and track error counts. Once every TD in an URB has completed, `fhci_urb_complete_free()` recycles all TDs, possibly detaches an idle ED, updates final URB status, releases the HCD lock around `usb_hcd_giveback_urb()`, and reacquires it afterward.

## Dependencies
This file uses Linux list APIs, USB HCD unlink/giveback APIs, USB pipe flags, and FHCI structures/status constants declared in `fhci.h`. It is tightly coupled to `fhci-sched.c`, which calls queue movement functions from interrupt/tasklet paths, and to `fhci-mem.c`, which supplies recycling helpers.

## Integration Points
- Completion path is entered from `process_done_list()` in `fhci-sched.c`.
- URB unlink flow initiated by `fhci_urb_dequeue()` eventually uses `fhci_del_ed_list()`.
- `fhci_urb_complete_free()` intentionally drops `fhci->lock` while giving URBs back to the USB core, matching common HCD callback expectations.
- ED state transitions (`FHCI_ED_SKIP`, `FHCI_ED_HALTED`, `FHCI_ED_URB_DEL`) are shared with scheduler scanning.

## Risks
- `free_urb_priv()` assumes every `urb_priv->tds[i]` is valid; failed partial TD construction upstream would make cleanup unsafe.
- Lock dropping in `fhci_urb_complete_free()` is required but creates reentrancy exposure; callers must be prepared for endpoint/URB state to change around giveback.
- List operations assume TD nodes are on the expected lists; misuse can corrupt ED, frame, or done queues.
- Status translation order matters because status is a bitmask and multiple error bits may be set.

## Test/Build Signals
This file builds into `fhci-y`. Runtime validation should cover normal URB completion, short reads with and without `URB_SHORT_NOT_OK`, STALL and timeout propagation, isochronous per-packet status updates, URB dequeue while active, endpoint disable, and repeated completion/giveback without list corruption.
