# Research: sources/linux/drivers/usb/host/fhci-sched.c

## Purpose
`fhci-sched.c` is FHCI's scheduler, interrupt handler, connection-state engine, and deferred completion processor. It chooses which ED/TDs to transmit in each USB frame, confirms hardware packet results, handles SOF/timer/USB events, tracks connect/disconnect transitions, and queues completed TDs back to the USB core through a tasklet.

## Important APIs/Data Structures
- `fhci_schedule_transactions()` scans isochronous, interrupt, control, and bulk lists in priority order.
- `add_packet()` converts the current ED/TD into a `struct packet`, assigns frame budget, and calls `fhci_host_transaction()`.
- `fhci_transaction_confirm()` consumes a confirmed packet and updates TD status, toggle, actual length, retry counters, and done-list movement.
- `fhci_irq()` handles QE USB events such as reset, SOF/SFT, TX confirmation/error, multi-frame/start-frame errors, and idle/connect detection.
- `fhci_frame_limit_timer_irq()` handles the GTM timer that caps per-frame transmission time.
- `fhci_device_connected_interrupt()` and `fhci_device_disconnected_interrupt()` update FHCI port state and virtual root-hub status/change bits.
- `fhci_queue_urb()` builds FHCI EDs and TD chains from submitted URBs.
- `DECLARE_TASKLET_OLD(fhci_tasklet, process_done_list)` defines the deferred URB completion tasklet.

## Control Flow
URB enqueue eventually calls `fhci_queue_urb()`, which creates or reuses an ED, derives transfer mode/speed/max packet, computes ISO start frames, initializes data toggle state, fills TDs according to pipe type, adds the ED to the correct controller list if idle, appends TDs, and increments active URB count.

Scheduling is frame-oriented. `fhci_schedule_transactions()` rotates the active frame when the previous frame ended, schedules periodic transfers first when the frame is empty, then schedules control and bulk transfers subject to byte/time budgets. `scan_ed_list()` skips inactive or still-in-progress TDs, handles deletion state, checks periodic intervals, calls `add_packet()`, rotates list heads for fairness, and can push dummy BDs when the frame budget is exhausted.

Interrupt flow is split. `fhci_irq()` reads and clears masked USB events under `fhci->lock`, delegates SOF, TX confirmation, connect/disconnect, and abort handling, then unlocks. Timer IRQ marks frame transmission ended when the time budget expires and resumes scheduling. Completed TDs are processed later in `process_done_list()`, which disables FHCI/timer IRQs, drains the done list, updates URBs, handles unlink/halt cleanup, and gives back completed URBs.

## Dependencies
This file depends on FHCI register accessors, QE commands, GTM timer APIs, Linux USB HCD URB/link APIs, tasklets, spinlocks, and helper routines from `fhci-tds.c`, `fhci-q.c`, `fhci-mem.c`, `fhci-hub.c`, and `fhci-hcd.c`. It relies on shared constants in `fhci.h` for frame budgets, port states, packet flags, and TD error bits.

## Integration Points
- Main interrupt callback is registered as `.irq = fhci_irq` in `fhci-hcd.c`.
- The timer IRQ is requested by `of_fhci_probe()` and wired to `fhci_frame_limit_timer_irq()`.
- Hardware transaction submission and confirmation are delegated to `fhci-tds.c`.
- Virtual root-hub state changes are visible through `fhci-hub.c` callbacks.
- URB/TD resource cleanup uses queue functions in `fhci-q.c`.

## Risks
- Scheduling runs in interrupt context with strict locking assumptions; sleeping or long operations would be unsafe.
- The frame budget logic combines byte count, software transaction time, SOF timer count, and dummy BDs; regressions can cause missed frames or starve transfer classes.
- Error and NAK handling is nuanced: nonfatal errors retry, NAK resets error count, and fatal errors halt EDs. Incorrect classification can hang endpoints or report wrong URB status.
- Comments note an ISO frame-counter rollover FIXME; exotic isochronous schedules may be under-tested.
- Global tasklet state is assigned per-controller in `fhci_mem_init()`, which may be fragile if multiple FHCI controllers are present.

## Test/Build Signals
This file builds into `fhci-y`. Validation should include SOF/timer interrupt activity, connect/disconnect detection, enumeration at full and low speed, control/bulk/interrupt traffic, isochronous scheduling where supported, URB unlink during active transfer, recovery from NAK/STALL/timeout, and absence of stuck active-frame TDs after port disable or hardware abort.
