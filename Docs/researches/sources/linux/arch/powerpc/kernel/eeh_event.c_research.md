# Research: sources/linux/arch/powerpc/kernel/eeh_event.c

## Purpose
Implements the asynchronous EEH event queue and worker thread that moves failure processing out of interrupt context into a recoverable kernel thread context.

## Important APIs/data structures
- Global queue state: `eeh_eventlist_lock`, `eeh_eventlist_event`, and `eeh_eventlist`.
- `eeh_event_handler()`: worker thread loop.
- `eeh_event_init()`: starts kernel thread `eehd`.
- `__eeh_send_failure_event()`, `eeh_send_failure_event()`, and `eeh_remove_event()`.
- `struct eeh_event` objects carrying an optional `struct eeh_pe *`.

## Control flow
- Detection paths call `eeh_send_failure_event()`, which may drop the event if debugfs disabled recovery.
- `__eeh_send_failure_event()` allocates an event atomically, optionally records a stack trace, marks the PE `EEH_PE_RECOVERING` to keep it alive, queues the event, and completes the worker.
- `eeh_event_handler()` waits for completion, removes one event, then dispatches either `eeh_handle_normal_event(pe)` or `eeh_handle_special_event()` before freeing the event.
- `eeh_remove_event()` purges duplicate or superseded queued events, optionally by PHB scope.

## Dependencies
- Depends on kernel threads, completions, list/spinlock primitives, stack tracing, and the recovery logic in `eeh_driver.c`.

## Integration points
- Sits between detection in `eeh.c` and recovery execution in `eeh_driver.c`.
- Used by special-event purge logic when PHB-wide failures supersede individual events.

## Risks
- Queue management must preserve PE lifetime; the explicit early `EEH_PE_RECOVERING` mark is key to avoiding use-after-free during hotplug races.
- Purging logic must not drop the only event for an isolated PE unless the caller is intentionally forcing that.

## Test/build signals
- Build signal is successful creation of the `eehd` thread entrypoint.
- Runtime signals include `eehd` thread startup, queued recovery after interrupt-context detection, and absence of duplicate cascading recoveries for the same PE.
