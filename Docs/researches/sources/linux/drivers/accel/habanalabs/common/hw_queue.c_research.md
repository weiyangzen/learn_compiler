# Research: sources/linux/drivers/accel/habanalabs/common/hw_queue.c

## Purpose
This file manages Habanalabs hardware/internal/CPU queue objects and the scheduling of command submissions onto them. It owns queue memory allocation, queue pointer accounting, completion-queue reservation checks, signal/wait synchronization packet setup, CS mirroring, and queue reset/destruction.

## Important APIs and data structures
`hl_hw_queue_add_ptr`, `queue_ci_get`, and `queue_free_slots` implement queue index arithmetic over the doubled-length producer/consumer pointer scheme used by the driver.

`hl_hw_queue_submit_bd` emits a buffer descriptor into an external or hardware queue, optionally mirrors the BD into DRAM-backed queue memory, advances `pi`, and rings the device doorbell.

`hl_hw_queue_schedule_cs` is the central submission entry point. It validates queue capacity, reserves CQ slots for external queues, initializes signal/wait or collective submissions, runs ASIC pre-schedule hooks, records the CS in shadow/mirror structures, starts timeout detection, and submits each job to its queue-specific scheduler.

Queue-specific helpers are split across `ext_queue_schedule_job`, `int_queue_schedule_job`, and `hw_queue_schedule_job`.

Synchronization support is built around `init_signal_cs`, `init_wait_cs`, `init_signal_wait_cs`, `hl_hw_queue_encaps_sig_set_sob_info`, and the per-queue `sync_stream_prop`/`hw_sob` state.

Lifecycle helpers `hl_hw_queues_create`, `hl_hw_queues_destroy`, and `hl_hw_queue_reset` manage the queue array in `hdev->kernel_queues`.

## Control flow
Queue creation starts in `hl_hw_queues_create`: allocate the queue array sized by `asic_prop.max_queues`, copy queue properties from `asic_prop.hw_queues_props[]`, and call `queue_init` per queue. `queue_init` dispatches to type-specific allocators for external, internal, CPU, or HW queues, then initializes sync-stream metadata.

Submission starts in `hl_hw_queue_schedule_cs`. Under the ASIC hw-queue lock it first requires an operational device, then walks all queues referenced by `cs->jobs_in_queue_cnt[]` and runs the matching sanity checker:

- External queues validate free queue entries and optionally reserve CQ slots.
- Internal queues validate against `int_queue_len`.
- HW queues validate queue capacity only.

If the CS is a signal or wait submission, `init_signal_wait_cs` generates the synthetic synchronization CB and updates SOB bookkeeping. The function then calls `asic_funcs->pre_schedule_cs`, records the CS in `shadow_cs_queue`, optionally updates encapsulated-signal metadata, links the CS into the mirror list, starts TDR work for the first timeout-eligible entry, and finally walks `cs->job_list` to submit each job by queue type.

The queue-specific submission paths differ:

- External queues may append end-of-CB packets pointing at the completion queue and store `job` in `shadow_queue`.
- Internal queues write a `struct hl_bd` through `asic_funcs->pqe_write`.
- HW queues encode completion offset/data into BD control fields and submit the selected CB address directly.

Reset and teardown paths zero `pi`/`ci`, optionally reset sync-stream SOB state, and free queue backing memory unless the queue is a fixed internal queue.

## Dependencies
This file depends on the common device/CS/job definitions in `habanalabs.h`, on DMA allocation helpers, on completion-queue structures from the IRQ subsystem, and on many ASIC callbacks such as `ring_doorbell`, `add_end_of_cb_packets`, `pqe_write`, `gen_signal_cb`, `gen_wait_cb`, `pre_schedule_cs`, `collective_wait_init_cs`, and sync-address helpers.

It also integrates with fence/completion code through `struct hl_cs_compl`, `hl_fence_put`, staged CS tracking, and delayed-work based timeout detection.

## Integration points
This file sits between command-submission parsing and interrupt completion:

- Upstream submission code builds `struct hl_cs` and `struct hl_cs_job` objects consumed here.
- Interrupt handlers later consume `shadow_queue` and `shadow_cs_queue` entries created here to finish jobs/CSes.
- ASIC-specific queue behavior is injected almost entirely through `hdev->asic_funcs`.

The sync-stream/SOB paths also integrate with encapsulated-signal management and staged-CS sequencing maintained elsewhere in the driver.

## Risks
The queue/CQ accounting is concurrency-sensitive. External queue submission reserves CQ slots before submission and must unwind them correctly on every failure path; mistakes here cause hangs or false "queue full" conditions.

Signal/wait handling is subtle because it mixes SOB reference counting, fence completion state, and queue lock ordering. Bugs here are likely to surface as deadlocks, use-after-reset on SOBs, or waits that never complete.

The file assumes queue-type metadata from `asic_prop.hw_queues_props[]` is correct. A bad queue classification would route submissions through the wrong memory format and corrupt device communication.

`hl_hw_queue_update_ci` intentionally increments CI for jobs that will never produce completions. Any mismatch between "needs completion" policy and actual device behavior breaks queue slot reclamation.

## Test and build signals
Build success ties this file to a large portion of the submission stack: queue property definitions, ASIC callbacks, CS/job structures, sync-stream metadata, and timeout work items must all match.

Runtime signals include queue-full debug logs, CQ reservation failures, staged CS lookup failures, encapsulated-signal lookup failures, and timeout scheduling behavior for the first mirrored CS.

Useful validation points are queue creation/destruction, mixed queue-type submissions, signal/wait CS flows, encapsulated signal handling, and reset behavior preserving no stale `pi`/`ci` state.
