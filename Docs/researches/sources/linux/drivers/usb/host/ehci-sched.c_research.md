# Research: sources/linux/drivers/usb/host/ehci-sched.c

## Purpose
`ehci-sched.c` implements EHCI periodic scheduling for interrupt and isochronous transfers. It manages the hardware periodic frame list and software shadow list, reserves high-speed and TT bandwidth, schedules interrupt QHs, schedules high-speed iTD and split full/low-speed siTD isochronous streams, scans periodic completions, and recycles periodic descriptors safely after hardware use.

## Important APIs/Data Structures
- `union ehci_shadow` mirrors periodic hardware list entries for QH, iTD, siTD, and FSTN traversal.
- `struct ehci_per_sched` stores phase, period, uframe, split masks, and bandwidth reservation metadata for QHs and iso streams.
- `struct ehci_tt` tracks per-transaction-translator bandwidth and endpoint users.
- `periodic_unlink()`, `periodic_next_shadow()`, and `shadow_next_periodic()` keep hardware and shadow periodic lists synchronized.
- `qh_schedule()`, `qh_link_periodic()`, `qh_unlink_periodic()`, `intr_submit()`, and `scan_intr()` implement interrupt transfer scheduling.
- `iso_stream_find()`, `iso_stream_schedule()`, `itd_submit()`, `sitd_submit()`, `itd_complete()`, `sitd_complete()`, and `scan_isoc()` implement isochronous transfer lifecycle.

## Control Flow
Interrupt submission first creates/reuses a QH through shared queue code, reserves a feasible phase/uframe with `qh_schedule()`, appends TDs, and links the QH into every relevant periodic frame. Interrupt scan calls `qh_completions()` and either unlinks immediately on errors or delays unlink for newly empty QHs. Isochronous submission finds or creates an endpoint stream, allocates detached iTDs or siTDs, schedules a start position using current frame index, cache threshold, URB ASAP policy, bandwidth, and TT availability, links descriptors into periodic frames, and enables the periodic schedule. Periodic scanning advances from `last_iso_frame` to current frame, removes completed iTD/siTD entries, calls completion handlers, gives back URBs on the last packet, and delays descriptor reuse via cached free lists and timer-driven freeing.

## Dependencies
The scheduler depends on descriptor and state definitions in `ehci.h`, QH/QTD helpers from `ehci-q.c`, timer events from `ehci-timer.c`, USB core timing helpers such as `usb_calc_bus_time()`, TT topology from `struct usb_device`, DMA pools, memory barriers, and EHCI register frame-index reads. Optional `CONFIG_USB_EHCI_TT_NEWSCHED` switches TT collision logic from frame-list scanning to budget-table scheduling.

## Integration Points
The file integrates with `ehci->periodic` and `ehci->pshadow`, `ehci->intr_qh_list`, `ehci->cached_itd_list`, `ehci->cached_sitd_list`, bandwidth arrays, TT list, root-hub schedule state, and HCD bandwidth accounting fields. `enable_periodic()`/`disable_periodic()` coordinate with `ehci_poll_PSS()` in the timer code. The async queue code calls shared QH completion and QH append helpers, while this file supplies interrupt-specific `qh_schedule()` and unlink handling.

## Risks
Periodic scheduling is sensitive to off-by-one frame/uframe math, wraparound, and hardware cache thresholds. TT scheduling must preserve full/low-speed bus time and split/complete-split spacing; old and new TT schedulers have different collision models. FSTN support is mostly absent, so some late split cases are rejected. Descriptor reuse is intentionally delayed because some silicon corrupts quickly reused periodic descriptors. Completion callbacks may resubmit URBs and modify lists, requiring restart logic in `scan_isoc()`. `sitd_slot_ok()` mutates `stream->ps.cs_mask` while selecting a slot, so callers rely on one successful slot finalizing stream split masks.

## Test/Build Signals
Build signals include EHCI HCD with periodic transfer support and optional TT new scheduler variants. Runtime validation should cover high-speed interrupt endpoints, full/low-speed interrupt endpoints through TTs, high-bandwidth interrupt endpoints, high-speed isochronous IN/OUT, split isochronous IN/OUT through hubs, URB_ISO_ASAP and underrun behavior, schedule-full `-ENOSPC` handling, AMD PLL quirk transitions during isochronous activity, and no periodic-list corruption under concurrent completion/resubmission.
