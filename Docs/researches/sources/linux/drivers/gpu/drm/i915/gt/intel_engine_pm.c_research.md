# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_pm.c

## Purpose
This file implements per-engine runtime PM wakeref behavior. It defines engine unpark/park callbacks, resets pinned contexts after idle, switches to a safe kernel context before powerdown, handles idle barriers, initializes heartbeat/PM state, and resets non-kernel pinned contexts after suspend-like corruption.

## Important APIs/Data Structures
- Public functions: `intel_engine_init__pm()` and `intel_engine_reset_pinned_contexts()`.
- Wakeref callbacks: `__engine_unpark()` and `__engine_park()` via `wf_ops`.
- Helpers: `intel_gsc_idle_msg_enable()`, `dbg_poison_ce()`, `switch_to_kernel_context()`, `__queue_and_release_pm()`, `call_idle_barriers()`, and latency callback `duration()`.
- Uses `engine->wakeref`, `engine->kernel_context`, `engine->pinned_contexts_list`, `engine->barrier_tasks`, breadcrumbs, heartbeat, and GT PM wakerefs.

## Control Flow
Unpark obtains a GT PM reference, waits for stale kernel-context inflight use to drain, optionally poisons the context image in debug builds, resets the kernel context image, calls backend `unpark`, unparks breadcrumbs, and schedules heartbeat. Park first tries to submit a barrier-priority request on the kernel context so the GPU is safe to power down; if that request is queued, parking returns `-EBUSY` and completes later. Once safe, it flushes idle barriers, parks heartbeat and breadcrumbs, calls backend `park`, and asynchronously releases the GT PM reference.

## Dependencies
- Engine/context/request/ring APIs, breadcrumbs, heartbeat, GT PM, RC6, shmem utilities, and GT registers.
- Uses dma-fence callbacks to measure parking request latency.

## Integration Points
- `intel_engine_cs.c` invokes `intel_engine_init__pm()` during common engine setup.
- Context pinning calls PM "might get" helpers from the header side.
- Heartbeat and breadcrumbs are tightly coupled to engine awake/parked state.
- GSC engine idle messaging is configured here for media GT platforms.

## Risks
- Parking bypasses normal timeline locking for the kernel context and relies on engine PM exclusivity; ordering is fragile.
- Incorrect wakeref handoff can underflow PM counts or permit powerdown while the GPU still references context images.
- Debug poisoning is useful but depends on safe object locking/mapping.

## Test/Build Signals
- Includes `selftest_engine_pm.c` under selftest builds.
- `GEM_BUG_ON()` checks kernel context validity, seqno/HWSP consistency, and active counts.
- Engine latency EWMA is updated from parking request fence callbacks.
