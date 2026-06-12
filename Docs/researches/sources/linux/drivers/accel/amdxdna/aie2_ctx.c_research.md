# Research: sources/linux/drivers/accel/amdxdna/aie2_ctx.c

## Purpose
This file manages AIE2 hardware contexts and job scheduling for the AMD XDNA driver. It owns context initialization/finalization, resource allocation, DRM scheduler integration, timeout recovery, debug-buffer control, and submission fencing.

## Important APIs/data structures
- `struct aie2_ctx_health`: driver-defined health payload reported on timeouts.
- Job lifecycle helpers: `aie2_job_release()`, `aie2_job_put()`, `aie2_sched_notify()`.
- Context lifecycle: `aie2_hwctx_init()`, `aie2_hwctx_fini()`, `aie2_hwctx_suspend()`, `aie2_hwctx_resume()`.
- Scheduler backend: `aie2_sched_job_run()`, `aie2_sched_job_free()`, `aie2_sched_job_timedout()`, `sched_ops`.
- Submission/configuration APIs: `aie2_hwctx_config()`, `aie2_hwctx_sync_debug_bo()`, `aie2_cmd_submit()`.
- Internal state in `struct amdxdna_hwctx_priv`: scheduler, syncobj, command buffers, I/O lock, mailbox channel, counters, and wait queues (definition is external but heavily used here).

## Control flow
`aie2_hwctx_init()` allocates private state, pins the client heap BO, allocates per-slot device command buffers, initializes a DRM scheduler/entity, computes eligible column placements, powers the device up, allocates firmware resources, maps the host heap into firmware, and creates a syncobj used to track submission sequence numbers. Job execution runs through DRM scheduler callbacks: `aie2_sched_job_run()` selects a mailbox command path (`aie2_execbuf()`, single-command-list, multi-command-list, or driver-command helpers), arms output fences, and preserves MM references until completion. Responses call one of the response handlers, which set command state or error state on the command BO and then funnel into `aie2_sched_notify()`. On timeout, `aie2_sched_job_timedout()` marks the job, optionally fetches firmware app-health state, destroys/restarts the hardware context under `dev_lock`, and returns `DRM_GPU_SCHED_STAT_RESET`. Finalization waits for in-flight jobs to drain, tears down scheduler/entity/syncobj state, releases firmware resources, unpins BOs, and frees the private context.

## Dependencies
- DRM scheduler, syncobj, GEM, and fence infrastructure.
- HMM/mmu-interval paths for user-memory invalidation recovery in `aie2_populate_range()`.
- Power management hooks `amdxdna_pm_resume_get_locked()` / `amdxdna_pm_suspend_put()`.
- Firmware/messaging hooks from `aie2_message.c`, especially context create/destroy, map-host-buffer, CU config, app health, and execution paths.
- Resource allocator `xrs_*` calls unless the device is in temporal-only mode.

## Integration points
- Central bridge between user-visible hardware contexts and firmware mailbox channels.
- Integrates with GEM BO reservation/fencing so submitted jobs serialize correctly with memory ownership.
- Uses firmware context IDs and mailbox channels produced by `aie2_message.c`.
- Interacts with HMM invalidation and per-client heaps, showing the driver expects shared host/device memory workflows.

## Risks
- Timeout recovery is invasive: it tears down and recreates firmware contexts while jobs and fences exist, so lifetime coupling is complex.
- Submission retry around HMM-invalid mappings depends on careful lock dropping/reacquisition; regressions could deadlock or spin.
- The context init/fini paths cross many subsystems (GEM, scheduler, PM, XRS, firmware), so partial-failure cleanup correctness is critical.
- The file relies on `dev_lock` discipline in several entry points and even temporarily unlocks it inside fini to destroy scheduler state, which is subtle.

## Test/build signals
- The file encodes a hard timeout policy: `HWCTX_MAX_TIMEOUT` is 60 seconds, and idle waits use two-second fence waits during suspend/fini.
- It creates command buffers sized to `MAX_CHAIN_CMDBUF_SIZE`, directly coupling builds to the message-format limits in `aie2_msg_priv.h`.
- Successful link/build depends on many adjacent driver objects listed in `amdxdna-y`, making full-driver compilation the main integration signal.
