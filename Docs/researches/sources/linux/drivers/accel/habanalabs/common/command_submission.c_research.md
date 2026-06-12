# Research: sources/linux/drivers/accel/habanalabs/common/command_submission.c

## Purpose
This file is the command submission and wait-path core for the common Habanalabs driver. It turns user ioctl payloads into `hl_cs` command submission objects, expands them into `hl_cs_job` queue jobs, coordinates staged submissions, signal/wait semantics, timeout detection, rollback, completion propagation, and user wait APIs for single CS, multi-CS, and interrupt-based waits.

## Important APIs/data structures
- `struct hl_cs`: per-submission state object carrying sequence number, type, completion fence, job list, staged-submission metadata, timeout state, and context ownership.
- `struct hl_cs_job`: per-queue job generated from one CS chunk; stores queue type, CB references, parsed/patched buffers, timestamp, and completion work item for external queues.
- `struct hl_fence` / `struct hl_cs_compl`: completion primitive for CS waiting, error delivery, timestamps, and multi-CS interaction.
- `struct hl_cs_outcome_store`: bounded store of recent completed CS outcomes used when fences have already been dropped before a user wait arrives.
- `struct multi_cs_completion` and `struct multi_cs_data`: shared state for `HL_WAIT_CS_FLAGS_MULTI_CS`, including stream-master bitmaps and shared completion objects.
- `struct wait_interrupt_data` and `struct hl_user_pending_interrupt`: internal state for interrupt-based waits and timestamp registration.
- `hl_cs_ioctl()`: top-level CS ioctl dispatcher. It runs validation, optional context-switch/restore work, maps flag combinations to CS subflows, and writes back status/sequence/handle data.
- `hl_wait_ioctl()`: top-level wait ioctl dispatcher for single CS, multi-CS, and interrupt-based waits.
- `hl_cs_allocate_job()`, `cs_parser()`, `hl_complete_job()`: job allocation, ASIC-specific parse handoff, and job teardown/completion.
- `hl_multi_cs_completion_init()`, `hl_cs_poll_fences()`, `hl_multi_cs_wait_ioctl()`: multi-CS wait subsystem.

## Control flow
- Submission starts in `hl_cs_ioctl()`, which calls `hl_cs_sanity_checks()` to validate padding, device state, supported flags, mutually-exclusive CS type bits, and chunk-count invariants.
- `hl_cs_ctx_switch()` may run an ASIC context switch and restore-phase submission before the execute path. If the switch fails with timeout or busy, it records that a soft reset is needed after the ioctl unwinds.
- `hl_cs_ioctl()` decodes the effective CS type and dispatches to specialized handlers for signal/wait, signal reservation, engine-control commands, engine-core commands, PCI HBW flush, or the default execute path.
- The default path in `cs_ioctl_default()` copies user chunks, allocates an `hl_cs`, applies staged-submission metadata, creates one `hl_cs_job` per chunk, validates queue indices and CB handles, invokes `cs_parser()` per job, and records stream-master queue usage for multi-CS waits.
- Jobs requiring hardware or external completion take an extra `hl_cs` reference before scheduling. `hl_hw_queue_schedule_cs()` is the handoff point to lower queue management code.
- Completion eventually converges in `hl_complete_job()` and `cs_do_release()`. `hl_complete_job()` drops per-job resources and decrements the owning CS when the job type participates in completion accounting.
- `cs_do_release()` is the terminal CS release path. It marks the CS completed, finishes any leftover internal jobs, removes debugfs tracking, updates the shadow CS ring, propagates timeout/abort/busy errors into the fence, stores completion outcomes for late waiters, completes fence waiters, signals multi-CS waiters, releases SOB and encapsulated-signal references, drops the context reference, and frees the CS.
- Timeout handling is anchored by `cs_timedout()` and the TDR helpers. `cs_handle_tdr()` ensures only the proper staged member owns timeout tracking and queues timeout work for the next eligible CS after completion.
- Rollback paths such as `cs_rollback()` and `hl_cs_rollback_all()` are used during submission errors and device reset/cleanup to unwind queued work, release jobs, release pending interrupts, and force completion of waiters.
- Wait flow for a single CS goes through `_hl_cs_wait_ioctl()`, `hl_ctx_get_fence()`, and `hl_wait_for_fence()`. If the live fence no longer exists, the code falls back to the context outcome store and reports either `COMPLETED` with `GONE` or `BUSY`.
- Multi-CS wait flow allocates a shared completion slot, gathers all fences under the same context lock, publishes relevant stream-master queue bits, polls current completion state, and if needed blocks on the shared completion until one relevant CS finishes.
- Interrupt waits choose a user or common interrupt object, then either register a kernel timestamp record or block on a completion tied to CQ counter values or a user memory location.

## Dependencies
- Uses context lifetime and fence lookup helpers from `context.c`, especially `hl_ctx_get()`, `hl_ctx_put()`, `hl_ctx_get_fence()`, and `hl_ctx_get_fences()`.
- Uses device-level reset and notifier hooks such as `hl_device_operational()`, `hl_device_cond_reset()`, and `hl_notifier_event_send_all()`.
- Relies heavily on ASIC callbacks in `hdev->asic_funcs`, including command parsing, queue scheduling support, SOB reset/group reset, context switch, and hardware queue operations.
- Uses debugfs tracking hooks from `debugfs.c` to expose live CS, job, and user-interrupt state.
- Uses CB, MMU, VM, and mmap-buffer helpers declared elsewhere through `habanalabs.h`, but this file itself treats them as service dependencies rather than defining their ownership rules.

## Integration points
- DRM ioctl entrypoints: `hl_cs_ioctl()` and `hl_wait_ioctl()` are user-facing integration points reachable through the driver’s ioctl table.
- Queueing layer: `hl_hw_queue_schedule_cs()`, `hl_hw_queue_update_ci()`, and queue index validation connect this file to lower hardware queue management.
- Reset path: `hl_cs_rollback_all()`, `hl_abort_waiting_for_cs_completions()`, and `hl_release_pending_user_interrupts()` are called from device reset/fini flows.
- Debug and observability: `hl_debugfs_add_cs()`, `hl_debugfs_remove_cs()`, `hl_debugfs_add_job()`, and matching removal helpers keep debugfs views current.
- Context management: context sequence state and the `cs_pending` ring are the bridge between submission and later wait ioctls.
- Eventfd/user notification: interrupt waits and decoder/common interrupt IDs tie this file into device event delivery.

## Risks
- Lifetime management is dense. `hl_cs`, `hl_cs_job`, fences, contexts, CBs, SOBs, and encapsulated signal handles all have separate refcount rules; a small sequencing bug can leak memory or free objects while async workers still reference them.
- Staged submission logic splits timeout ownership and completion ownership across different CS members. Regressions here can cause missing TDR, double release, or stranded staged references.
- Multi-CS wait correctness depends on ordering between fence polling, completion reinitialization, and `mcs_handling_done`. That logic is explicitly race-aware and easy to break during refactoring.
- Interrupt wait registration reuses timestamp records across interrupt lists and has lock-dropping/reacquisition behavior. Incorrect changes can create list corruption or stale registrations.
- Wait behavior for “gone” fences depends on the bounded outcome store. If the store overflows under load, older completions are intentionally lost, so user waits on old sequences may degrade to `GONE` without timestamp detail.
- Error handling intentionally maps some reset/abort conditions to `-EIO`, timeout to `-ETIMEDOUT`, and not-submitted rollback to `-EBUSY`; callers that assume a narrower status model can mis-handle device state.

## Test/build signals
- The file contains substantial defensive logging for invalid padding, unsupported flags, parse failures, queue validation failures, timeout, abort, and signal interruptions. Those logs are the main runtime signal when exercising ioctl paths.
- The presence of explicit rollback, `*_put()` symmetry, and completion status mapping suggests coverage should focus on failed parses, staged submission boundaries, multi-CS wakeups, interrupt wait cancellation, and reset during wait.
- Build-time coupling is strong to kernel APIs such as `kref`, `completion`, `copy_from_user`, workqueues, hash tables, and DRM types; interface changes in shared headers or ASIC callback tables will surface here quickly at compile time.
