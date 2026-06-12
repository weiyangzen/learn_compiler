# Research: sources/linux/drivers/usb/dwc2/hcd_queue.c

## Purpose

`hcd_queue.c` owns DWC2 host queue-head and queue-transfer-descriptor management. It allocates, initializes, schedules, deschedules, requeues, and frees `struct dwc2_qh` and `struct dwc2_qtd` objects, with special emphasis on periodic bandwidth reservation for interrupt and isochronous endpoints.

The file bridges Linux URB metadata to the DWC2 host scheduler. It computes bus-time costs, split transaction timing, high-speed and low/full-speed periodic bitmap reservations, retry delays after repeated NAKs, and frame numbers used by the interrupt path.

## Important APIs and Data Structures

- `struct dwc2_qh *dwc2_hcd_qh_create(...)` allocates a QH, initializes endpoint/scheduling metadata, and initializes descriptor-DMA data when configured.
- `void dwc2_hcd_qh_free(...)` cancels timers, releases TT info, tears down DDMA/unaligned buffers, and frees the QH. It must not be called with interrupts disabled or the driver spinlock held.
- `int dwc2_hcd_qh_add(...)` places a QH on the correct non-periodic or periodic schedule and enables SOF interrupts when needed.
- `void dwc2_hcd_qh_unlink(...)` removes a QH from active scheduling without freeing it.
- `void dwc2_hcd_qh_deactivate(...)` advances a QH after channel completion, reschedules periodic frame targets, or moves non-periodic QHs back to inactive/waiting lists when more QTDs remain.
- `void dwc2_hcd_qtd_init(...)` initializes a QTD from a URB, including control-transfer phase and split defaults.
- `int dwc2_hcd_qtd_add(...)` schedules the QH if needed and appends the QTD to its queue.
- Internal periodic helpers include `pmap_schedule()`, `pmap_unschedule()`, `dwc2_uframe_schedule_*()`, `dwc2_do_reserve()`, and `dwc2_do_unreserve()`.

Core data structures are `struct dwc2_qh`, `struct dwc2_qtd`, `struct dwc2_hsotg`, `struct dwc2_tt`, and `struct dwc2_hs_transfer_time`. The scheduler relies on list heads in `hsotg`, QH timers, QH frame fields, endpoint type/direction/speed, max packet/multiplier, split state, and periodic bitmap arrays.

## Control Flow

QH initialization derives endpoint properties from the URB pipe, reads `HPRT0` to decide whether split scheduling is needed, gets TT information for low/full-speed devices behind a high-speed hub, computes host and device bus time, and records intervals. Periodic endpoints defer actual reservation until the QH is added.

For non-periodic QHs, `dwc2_hcd_qh_add()` either queues immediately to `non_periodic_sched_inactive` or, after repeated split NAKs, parks the QH in `non_periodic_sched_waiting` and starts `wait_timer`. `dwc2_wait_timer_fn()` moves it back to inactive and triggers transaction queueing.

For periodic QHs, `dwc2_schedule_periodic()` validates max channel transfer size, cancels pending delayed unreserve, reserves bandwidth if needed, chooses the first frame, and adds the QH to the inactive or ready periodic list. Removing a periodic QH schedules `unreserve_timer` instead of immediately releasing bandwidth so drivers that resubmit reserved-bandwidth URBs keep their reservation.

The microframe scheduler uses two bitmap families. High-speed reservations use `hsotg->hs_periodic_bitmap` with microframe granularity. Low/full-speed reservations use TT-associated low-speed maps. `pmap_schedule()` reserves repeating time slots by reducing requested intervals with `gcd(interval, periods_in_map)`, checking every repetition, and setting matching bits. Split scheduling first finds low/full-speed time, then derives required high-speed start/complete split windows and tries to reserve matching high-speed slots.

After a transfer completes, `dwc2_hcd_qh_deactivate()` updates the next target frame. Periodic split continuations use `dwc2_next_for_periodic_split()`, while normal periodic starts use `dwc2_next_periodic_start()` and tolerate missed frames by moving to a future interval.

## Dependencies

The file depends on Linux bitmap, gcd, hrtimer, timer, USB bus-time, and list primitives. It includes local `core.h` and `hcd.h`, and relies on register definitions from `hw.h` through those headers. It calls DWC2 helpers for frame arithmetic, pipe decoding, TT reference management, descriptor-DMA QH setup/free, transaction selection, transaction queueing, and debug logging.

Hardware-facing decisions depend on `HPRT0` port speed bits, controller parameters such as `host_channels`, `max_transfer_size`, `uframe_sched`, and descriptor-DMA enablement, and scheduler constants defined elsewhere in the DWC2 HCD headers.

## Integration Points

`hcd_intr.c` calls `dwc2_hcd_qh_deactivate()` when a channel releases, and the SOF interrupt consumes the periodic lists that this file maintains. URB submission paths create QTD/QH objects and call `dwc2_hcd_qtd_add()`. Endpoint disable and URB dequeue paths unlink QHs and rely on the timer cancellation and QTD-list behavior here.

The file integrates with Linux hub TT state through `dwc2_host_get_tt_info()` / `dwc2_host_put_tt_info()` and per-TT periodic bitmaps. It also integrates with descriptor-DMA support through optional DDMA QH initialization and free hooks.

## Risks

- Periodic bitmap scheduling is complex and easy to break for non-power-of-two intervals, split transactions, and multi-TT hubs.
- Delayed unreserve and wait timers interact with `hsotg->lock`; mistakes can cause bandwidth leaks, double unreserve, or use-after-free.
- Frame arithmetic wraps at the DWC2 frame number limit. The code handles common cases but notes limitations for very large intervals.
- Split scheduling currently avoids some OUT cases where the first transaction is partial because other DWC2 code assumes simpler transfer shapes. This is a known functional constraint.
- The local source snapshot contains repeated lines such as duplicated `int ith_start` and duplicate debug calls. Those are notable compile or review risks in this subset.

## Test and Build Signals

Build validation should compile DWC2 host mode with and without descriptor-DMA and with microframe scheduling enabled. Runtime validation should include control/bulk traffic, periodic interrupt traffic, isochronous traffic, low/full-speed devices behind high-speed hubs, multi-TT hubs, repeated URB resubmission, URB dequeue, and endpoint disable while timers are pending.

Useful failure signals are `-ENOSPC` from scheduling, unexpected QH list warnings, timer warnings from delayed unreserve, periodic missed-frame debug output, and regressions in devices that rely on reserved periodic bandwidth.
