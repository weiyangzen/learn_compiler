# Research: sources/linux/drivers/usb/host/ehci-timer.c

## Purpose
`ehci-timer.c` centralizes delayed EHCI maintenance using one high-resolution timer and a compact set of event bits. It polls schedule status transitions, handles dead-controller shutdown, delays interrupt and async QH unlink completion, frees cached isochronous descriptors after hardware no longer uses them, recovers lost IAA interrupts, defers schedule disable operations, and runs the I/O watchdog.

## Important APIs/Data Structures
- `enum ehci_hrtimer_event` in `ehci.h` defines event IDs that must remain aligned with `event_delays_ns[]` and `event_handlers[]`.
- `ehci_set_command_bit()` and `ehci_clear_command_bit()` update `ehci->command`, write USBCMD, and read back to flush posted writes.
- `ehci_enable_event()` records an event timeout and starts `ehci->hrtimer` if it is the lowest-numbered pending event.
- Poll handlers `ehci_poll_ASS()` and `ehci_poll_PSS()` reconcile CMD_ASE/CMD_PSE with STS_ASS/STS_PSS and start/stop schedules based on activity counts.
- `ehci_handle_controller_death()`, `ehci_handle_start_intr_unlinks()`, `ehci_handle_intr_unlinks()`, `start_free_itds()`, `end_free_itds()`, `ehci_iaa_watchdog()`, and `turn_on_io_watchdog()` provide delayed maintenance entry points.
- `ehci_hrtimer_func()` dispatches expired enabled events under `ehci->lock`.

## Control Flow
Subsystem code calls `ehci_enable_event()` with an event ID and reschedule policy. The function records absolute timeout and ensures the timer points at the earliest event by enum order. When the timer fires, `ehci_hrtimer_func()` locks the controller, snapshots and clears enabled events, resets `next_hrtimer_event`, and iterates set bits. Expired events call their handler; future events are re-enabled without recalculating timeout. Handlers may schedule more events, update command bits, walk unlink lists, free cached descriptors, or invoke `ehci_work()`.

## Dependencies
The file depends on `struct ehci_hcd` timer fields, EHCI register access helpers, queue functions such as `end_unlink_async()` and `unlink_empty_async()`, scheduler functions such as `start_unlink_intr()`/`end_unlink_intr()`, isochronous descriptor pools, Linux hrtimer and ktime APIs, and EHCI status/command register definitions.

## Integration Points
Queue and scheduler code use these events to avoid busy-waiting and to respect hardware latency after schedule and unlink changes. The async code relies on `EHCI_HRTIMER_IAA_WATCHDOG`, `EHCI_HRTIMER_ACTIVE_UNLINK`, and `EHCI_HRTIMER_ASYNC_UNLINKS`. The periodic scheduler relies on interrupt unlink and free-iTD events. The root HCD work path is invoked by `EHCI_HRTIMER_IO_WATCHDOG` to recover missing interrupts or keep isochronous processing moving.

## Risks
Event enum ordering is semantically significant because only the lowest-numbered pending event drives the current timer expiration. Any new event must update `event_delays_ns[]` and `event_handlers[]` in lockstep. The design tolerates imprecise delays up to roughly twice the requested delay, so it must not be used for hard real-time requirements. Handlers run under `ehci->lock`, so they must avoid sleeping and be careful with callbacks that may indirectly change lists. Lost-IAA recovery intentionally treats late or missing interrupt state as a silicon erratum and forces unlink completion.

## Test/Build Signals
Build signals include hrtimer support and complete EHCI queue/scheduler symbols. Runtime signals include stable async and periodic schedule enable/disable, no stuck QHs after unlink, no leaked cached iTD/siTD descriptors, lost-IAA watchdog recovery on affected hardware, I/O watchdog progress when interrupts are missed, and dead-controller cleanup that halts DMA-facing state without trying to reset from timer context.
