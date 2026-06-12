# Research: sources/linux/drivers/gpu/drm/i915/gvt/sched_policy.c

## Purpose
This file implements the default GVT time-balanced vGPU scheduling policy. It maintains an active vGPU run queue, balances time slices by configured weight, selects busy vGPUs or the idle vGPU, drives scheduler reschedule requests, and cleans up MMIO engine ownership when a vGPU stops scheduling.

## Important APIs/Data Structures
- `struct vgpu_sched_data` stores list linkage, active/priority state, time accounting, allocated/remaining time slice, and per-vGPU scheduling control.
- `struct gvt_sched_data` stores the GVT pointer, hrtimer, scheduling period, active run queue, and next balance expiry.
- `intel_gvt_schedule()` is the main policy execution entry called by the service thread.
- `intel_gvt_init_sched_policy()` and `intel_gvt_clean_sched_policy()` install and remove policy ops.
- `intel_vgpu_init_sched_policy()`, `intel_vgpu_clean_sched_policy()`, `intel_vgpu_start_schedule()`, and `intel_vgpu_stop_schedule()` manage per-vGPU policy state.
- `intel_gvt_kick_schedule()` requests event-driven scheduling.

## Control Flow
Each active vGPU is inserted into `lru_runq_head` when scheduling starts and receives a short priority window. The hrtimer periodically requests scheduling through the GVT service thread. `intel_gvt_schedule()` clears schedule request bits, balances time slices every 100 ms, updates current-vGPU accounting, and runs the time-balanced selector.

Selection searches the run queue for a vGPU with pending workload. Priority-window vGPUs can run first; otherwise a vGPU must have positive remaining time. Selected vGPUs are moved to the tail of the LRU queue unless still in priority scheduling. If no busy vGPU exists, the idle vGPU is selected. `try_to_schedule_next_vgpu()` marks reschedule needed, waits for current workloads to drain, switches `current_vgpu`, clears reschedule, and wakes per-engine dispatch wait queues. Stopping a vGPU removes it from the run queue, clears current/next references, and switches any engine MMIO state it owns back to host.

## Dependencies
The file depends on GVT scheduler state, i915 engine iteration, hrtimers, kernel time helpers, workload queues, runtime PM, and `intel_gvt_switch_mmio()` from the MMIO context subsystem.

## Integration Points
- `kvmgt.c` service thread calls `intel_gvt_schedule()` for timer and event schedule requests.
- Workload submission queues supply `workload_q_head()` state used to detect pending work.
- `mmio_context.c` is called during vGPU stop to return engine MMIO ownership to host.
- vGPU creation/destruction and activation/release paths call per-vGPU scheduler lifecycle functions.

## Risks
Scheduling state is protected by `gvt->sched_lock`; callers must respect that locking or risk corrupting current/next vGPU state and run queues. Time accounting uses static stage state and weighted slices; zero or bad weights would break fairness calculations. Rescheduling waits for current workloads to drain, so stuck workloads can delay switching. Stop paths must coordinate runtime PM and MMIO context locking to avoid leaving an engine owned by a removed vGPU.

## Test/Build Signals
Build coverage checks scheduler ops and engine iteration. Runtime signals include hrtimer activity, service-thread schedule requests, vGPU start/stop debug messages, fair sharing under weighted workloads, idle-vGPU selection when queues are empty, and successful engine MMIO handoff during vGPU release.
