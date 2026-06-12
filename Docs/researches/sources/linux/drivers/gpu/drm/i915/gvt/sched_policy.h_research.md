# Research: sources/linux/drivers/gpu/drm/i915/gvt/sched_policy.h

## Purpose
This header defines the GVT scheduler-policy interface. It abstracts policy operations for global scheduler setup, per-vGPU state, schedule start/stop, and exposes the public scheduling entry points used by the service thread and vGPU lifecycle code.

## Important APIs/Data Structures
- `struct intel_gvt_sched_policy_ops` contains callbacks for global init/clean, per-vGPU init/clean, start scheduling, and stop scheduling.
- `intel_gvt_schedule()` runs the active scheduling policy.
- `intel_gvt_init_sched_policy()` and `intel_gvt_clean_sched_policy()` manage global policy lifetime.
- `intel_vgpu_init_sched_policy()`, `intel_vgpu_clean_sched_policy()`, `intel_vgpu_start_schedule()`, and `intel_vgpu_stop_schedule()` manage per-vGPU lifecycle.
- `intel_gvt_kick_schedule()` requests a service-thread scheduling pass.

## Control Flow
GVT device init installs policy ops with `intel_gvt_init_sched_policy()`. vGPU creation initializes per-vGPU policy data, activation starts scheduling, workload or event paths can kick scheduling, and vGPU release stops and cleans per-vGPU state. Device cleanup removes the global policy.

## Dependencies
The header forward-declares `struct intel_gvt` and `struct intel_vgpu` and otherwise avoids implementation dependencies. `sched_policy.c` implements the default policy behind this interface.

## Integration Points
- `kvmgt.c` calls global init/clean and uses scheduling from the service thread.
- vGPU lifecycle code calls per-vGPU init/start/stop/clean functions.
- Workload scheduling uses `intel_gvt_kick_schedule()` to request rescheduling after relevant events.

## Risks
The ops table assumes a single active policy installed in `gvt->scheduler.sched_ops`. Callers must observe scheduler locking rules defined by the implementation. Adding a new policy requires matching all callbacks because the wrapper functions call through the ops table without optional fallback behavior.

## Test/Build Signals
Compiler coverage verifies all callers see consistent prototypes. Runtime validation is indirect through successful GVT device initialization, vGPU activation/release, periodic scheduling, event-triggered scheduling, and clean shutdown.
