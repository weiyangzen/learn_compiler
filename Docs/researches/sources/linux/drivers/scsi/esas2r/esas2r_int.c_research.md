# Research: sources/linux/drivers/scsi/esas2r/esas2r_int.c

## Purpose

`esas2r_int.c` implements interrupt, outbound response, deferred work, reset, asynchronous event, and request-completion handling. It is the consumer side of the VDA request queue: it reads firmware completions, maps them back to `struct esas2r_request`, executes continuation callbacks, and schedules slower reset/discovery/target-reporting work outside the immediate interrupt path.

## Important APIs/Data Structures

- `esas2r_polled_interrupt()` services outbound-list and doorbell events without relying on a host IRQ, used during polling phases such as initialization/discovery.
- `esas2r_interrupt()` is the legacy shared interrupt handler. It latches adapter interrupt status and schedules the tasklet.
- `esas2r_msi_interrupt()` handles MSI directly and then runs deferred/tasklet work.
- `esas2r_adapter_interrupt()` processes latched interrupt status for legacy mode.
- `esas2r_get_outbound_responses()` drains the firmware outbound ring, validates handles, finds requests in `a->req_table`, sets `rq->req_stat`, copies response data, and drains a local completion list.
- `esas2r_do_deferred_processes()` starts deferred requests when reset/discovery/flash state allows.
- `esas2r_process_adapter_reset()`, `esas2r_process_bus_reset()`, `esas2r_chip_rst_needed_during_tasklet()`, and `esas2r_handle_chip_rst_during_tasklet()` abort outstanding work and coordinate recovery.
- `esas2r_do_tasklet_tasks()` performs reset, bus reset, port-change reporting, and deferred-request work.
- `esas2r_ae_complete()` parses asynchronous events and re-posts AE requests.
- `esas2r_complete_request()` is the central completion dispatcher for interrupt callbacks, sense/error handling, and final completion callbacks.

## Control Flow

For normal completions, firmware advances the outbound-list write pointer. The interrupt path clears the outbound interrupt, calls `esas2r_get_outbound_responses()`, walks from `a->last_read` to the firmware pointer, validates each response handle, removes the request from the active list, copies status/response data, and then calls `esas2r_complete_request()` outside the queue lock. Completion can invoke an `interrupt_cb`; if that callback leaves `RS_PENDING`, the same request is restarted for the next phase. Otherwise the request's final `comp_cb` is called.

Doorbell interrupts set flags for bus reset, heartbeat response, firmware panic, or firmware reset. Deferred processing is gated by `disable_cnt` and adapter flags. It starts discovery requests during discovery-pending windows, starts normal requests only when no chip reset, flash, or discovery blocks them, and schedules tasklet work when reset or port-change flags are present. Async event completions parse event records, convert endianness, queue firmware events, update LU target state for discovery, and repost the AE request.

## Dependencies

The file depends on `esas2r.h` for register access, adapter flags, request structures, completion helpers, target state, AE structures, discovery queueing, target database reporting, reset helpers, and VDA status codes. It relies on request producer behavior from `esas2r_io.c` and initialization of communication lists/request tables from `esas2r_init.c`.

## Integration Points

- Request completions feed SCSI, discovery, flash, NVRAM, config-init, ioctl, and AE state machines through callbacks stored in `struct esas2r_request`.
- Doorbell handling drives heartbeat, firmware panic/reset recovery, bus reset, and core-dump availability flags.
- Async LU events feed `esas2r_disc_queue_event()` and target state changes.
- Deferred request handling drains `a->defer_list` and calls either discovery-local or normal local request start functions.
- Sense data handling can call `esas2r_target_state_changed()` when SCSI additional sense data indicates LUN data changed.

## Risks

- Handle validation is central. A stale or mismatched request-table entry causes `esas2r_bugon()` and can leave completions skipped.
- Requests are removed from active/deferred lists in several reset paths. Double removal or missed removal can corrupt lists.
- MSI mode handles interrupts directly and also calls tasklet tasks, while legacy mode latches status and schedules a tasklet; changes must preserve both execution models.
- Completion callbacks can restart the same request by returning `RS_PENDING`, so callbacks must fully rebuild request fields and preserve request-table ownership.
- Reset throttling uses `chip_uptime` as a failure counter; incorrect timer updates could disable the adapter too aggressively or loop resets indefinitely.
- AE length validation protects against malformed firmware events. If bypassed, parsing variable-length events could overrun the response buffer.

## Test/Build Signals

There are no local tests. Build signals include successful linkage of interrupt handlers, deferred helpers, AE completion, and request completion callbacks. Runtime signals include handled IRQs, progressing outbound read pointers, reposted AE requests, heartbeat clearing on forced interrupts, bus reset reports, and absence of invalid handle or async-event-length warnings.
