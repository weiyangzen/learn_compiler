# Research: sources/linux/drivers/s390/crypto/ap_queue.c

## Purpose
`ap_queue.c` implements AP queue devices and their state machine. It sends requests with NQAP, receives replies with DQAP, resets queues, enables interrupts, exposes queue sysfs attributes, supports secure-execution bind/associate controls, and provides exported queue operations for AP clients.

## Important APIs/Data Structures
Important exported APIs are `ap_queue_create()`, `ap_queue_init_reply()`, `ap_queue_message()`, `ap_queue_usable()`, `ap_cancel_message()`, `ap_flush_queue()`, `ap_queue_prepare_remove()`, `ap_queue_remove()`, and `ap_queue_init_state()`. Internal state-machine handlers include `ap_sm_read()`, `ap_sm_write()`, `ap_sm_reset()`, `ap_sm_reset_wait()`, `ap_sm_setirq_wait()`, and `ap_sm_assoc_wait()`.

## Control Flow
New queues initialize locks, request/pending lists, timeout timer, qid, and optional secure-execution sysfs groups. `ap_queue_init_state()` moves the queue to operating/reset-start and immediately advances the state machine. `ap_queue_message()` enqueues a request, updates counters, and drains as much work as possible. Polling or interrupts call `ap_sm_event_loop()` to receive completed replies, submit queued requests, handle full queues, reset timeouts, and re-enable interrupts.

## Dependencies
The file depends on AP bus definitions, s390 AP instructions (`ap_nqap`, `ap_dqap`, `ap_rapq`, `ap_tapq`, `ap_aqic`, bind/associate calls), AP debug macros, and s390 AP tracepoints.

## Integration Points
`ap_bus.c` drives queue creation, removal, polling, and timeout callbacks. zcrypt queue/card drivers submit `ap_message` objects and provide receive callbacks. Secure-execution attributes depend on AP secure binding support.

## Risks
`receive` callbacks run from tasklet context. Cancellation removes software tracking but cannot remove already submitted hardware requests, so later unmatched replies are discarded. Reset/error paths must flush pending callbacks with `-EAGAIN` and avoid queue counter drift.

## Test/Build Signals
Signals include NQAP/DQAP tracepoints, queue sysfs attributes, successful request/reply callbacks, timeout-triggered reset, interrupt enablement, correct `ap_queue_usable()` results, and clean removal with timer deletion.
