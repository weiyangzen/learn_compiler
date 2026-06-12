# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.c

## Purpose
This file implements engine heartbeat monitoring. While an engine is active, it periodically submits kernel-context pulse requests to detect stalled submission/execution, flush idle barriers, escalate heartbeat priority, and trigger engine/GT error handling when progress stops.

## Important APIs/Data Structures
- Lifecycle/control: `intel_engine_init_heartbeat()`, `intel_engine_unpark_heartbeat()`, `intel_engine_park_heartbeat()`, `intel_gt_unpark_heartbeats()`, `intel_gt_park_heartbeats()`.
- Runtime controls: `intel_engine_set_heartbeat()`, `intel_engine_pulse()`, and `intel_engine_flush_barriers()`.
- Internal helpers: `next_heartbeat()`, `heartbeat_create()`, `heartbeat_commit()`, `reset_engine()`, and delayed work function `heartbeat()`.
- Uses `engine->heartbeat.work`, `engine->heartbeat.systole`, `engine->heartbeat.blocked`, `engine->props.heartbeat_interval_ms`, and scheduler priorities.

## Control Flow
Unpark schedules delayed heartbeat work. The worker flushes submission, checks the previous systole request, acquires an engine PM reference if awake, and either escalates a stuck heartbeat's priority, resets the engine, or creates a new kernel-context heartbeat request. Successful pulses add active barriers and may store the systole request. Disabling hangcheck or a zero interval cancels future pulses and releases the stored request.

## Dependencies
- Request creation/submission, context enter/exit, engine PM, scheduler priorities, GT reset/error handling, jiffies helpers, and DRM debug printing.

## Integration Points
- Initialized by `intel_engine_init__pm()`.
- Uses the per-engine pinned kernel context created by `intel_engine_cs.c`.
- Error paths call `intel_gt_handle_error()` and may ask GuC to identify hung contexts.
- Idle barrier flushing interacts with engine PM parking.

## Risks
- Heartbeat intervals shorter than preemption timeout can misattribute hangs or downgrade reset behavior; the setter warns about this.
- The worker must handle inactive PM state, wedged GTs, disabled schedulers, and timeline mutex contention without deadlocking.
- Stored systole requests require careful refcount cleanup on park/cancel.

## Test/Build Signals
- Includes `selftest_engine_heartbeat.c` under `CONFIG_DRM_I915_SELFTEST`.
- Debug builds can dump full engine state when a heartbeat stops ticking.
- Runtime return codes from `intel_engine_pulse()` and heartbeat set paths expose unsupported preemption or interrupted locking.
