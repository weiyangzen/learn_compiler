# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_submit.c

## Purpose
`xe_guc_submit.c` implements the Xe driver's GuC-backed submission backend for exec queues. It initializes GuC submission state, registers and deregisters queues with GuC firmware, builds workqueue items for jobs, manages queue scheduling state, handles GuC-to-host completion/error messages, and supports reset, pause, unpause, wedge, snapshot, and VF registration flows.

## Important APIs/Data Structures
- Public entry points include `xe_guc_submit_init`, `xe_guc_submit_enable`, `xe_guc_submit_disable`, reset/pause/start/stop helpers, GuC G2H handlers such as `xe_guc_sched_done_handler`, `xe_guc_deregister_done_handler`, reset/error handlers, snapshot helpers, and `xe_guc_contexts_hwsp_rebase`.
- Queue state is held in `q->guc->state` with atomic bits for registered, enabled, pending enable/disable/resume, destroyed, suspended, reset, killed, wedged, banned, and idle-skip-suspend.
- `guc->submission_state` owns the GuC ID manager, `exec_queue_lookup` xarray, submission lock, enabled/initialized flags, stop/reset blockers, and finalization waitqueue.
- GuC workqueue structures and snapshots are described by `xe_guc_submit_types.h`, including parallel scratch layout and `xe_guc_submit_exec_queue_snapshot`.
- Scheduler integration is through `xe_exec_queue` ops, `xe_gpu_scheduler`, `xe_sched_job`, `xe_sched_msg`, and DMA fences.

## Control Flow
- Initialization allocates GuC ID bookkeeping, initializes the xarray and lock, primes lockdep paths, and registers managed cleanup. Enablement programs global scheduling policy before setting submission enabled.
- Exec queue initialization allocates GuC IDs, initializes scheduling messages, sets policy KLVs, and chooses registration paths for single-LRC, multi-LRC, and multi-queue cases.
- Submission appends a workqueue item for the job, handles ring tail values and wrap/noop insertion, updates scheduler/job state, and uses GuC doorbell/CT paths to notify firmware.
- Scheduling state changes are serialized through scheduler messages. Enable, disable, suspend, resume, priority, timeslice, and preemption timeout changes set pending bits, send GuC actions, and are completed by G2H schedule-done handlers.
- Reset and wedge flows stop submission, mark affected queues, disable or deregister them, trigger cleanup, and coordinate replay or teardown after GuC restart.
- Pause/unpause paths walk registered queues, pause scheduling, revert or replay pending transitions, clear parallel LRC scratch, and restore queues when GuC submission resumes.

## Dependencies
- GuC firmware transport and ABI dependencies are `abi/guc_actions_abi.h`, `guc_actions_slpc_abi.h`, `guc_klvs_abi.h`, `xe_guc_ct`, `xe_guc_id_mgr`, `xe_guc_klv_helpers`, and `xe_uc_fw`.
- Queue and scheduler dependencies are `xe_exec_queue`, `xe_guc_exec_queue_types`, `xe_gpu_scheduler`, `xe_sched_job`, `xe_lrc`, `xe_ring_ops_types`, and DMA fence arrays.
- Device/runtime dependencies include `xe_gt`, `xe_device`, `xe_pm`, `xe_force_wake`, `xe_vm`, `xe_hw_engine`, `xe_mocs`, tracing, devcoredump, and GuC capture.

## Integration Points
- Called from GuC/GT bring-up to initialize and enable firmware submission and from suspend/reset paths to stop, pause, unpause, or wedge queues.
- Exposes G2H message handlers consumed by the GuC CT receive path for schedule completion, deregistration, reset, memory CAT, CGP context errors, CGP sync, and error capture.
- Supplies exec queue backend ops for submission, destruction, scheduler property updates, suspend/resume, active checks, and reset status.
- Feeds devcoredump/debug paths through exec queue snapshot capture/print/free and `xe_guc_submit_print`.
- Cooperates with SR-IOV VF paths via VF pause/unpause and `xe_guc_register_vf_exec_queue`.

## Risks
- The atomic queue state machine has many overlapping asynchronous transitions; missed bit clearing can leave queues stuck pending, suspended, or enabled.
- GuC ID xarray lifetime depends on deregistration completion and cleanup workers; leaks or early frees can corrupt G2H lookup.
- Reset/pause paths interact with scheduler messages and firmware callbacks, so ordering bugs can replay stale state after a GuC restart.
- Parallel and multi-queue registration depends on scratch layout, LRC metadata, and primary/secondary queue relationships.
- Timeout and wedge heuristics can affect user-visible hangs, job cancellation, and recovery quality.

## Test/Build Signals
- Compile coverage must include GuC submission enabled, execlist fallback disabled, SR-IOV VF/PF branches, and platforms with multi-LRC and multi-queue support.
- Runtime signals include successful queue registration/deregistration, schedule-done G2H processing, job completion fences, reset recovery, pause/unpause around GuC reset, and devcoredump snapshot output.
- Stress tests should exercise concurrent suspend/resume, priority/timeslice/preempt changes, queue destruction during pending GuC callbacks, and wedge/reset handling.
