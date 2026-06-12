# Research: sources/linux/drivers/base/power/runtime.c

## Purpose
This file is the runtime PM core for `struct device`. It owns runtime state transitions, usage-count driven policy, autosuspend timing, parent and supplier coordination, and force-suspend/force-resume helpers used during system sleep transitions.

## Important APIs/data structures
`struct device::power` is the central state container. This file updates `runtime_status`, `disable_depth`, `usage_count`, `child_count`, `request`, `request_pending`, `deferred_resume`, autosuspend timing fields, accounting fields, and `needs_force_resume`.

Key entry points are `__pm_runtime_idle()`, `__pm_runtime_suspend()`, `__pm_runtime_resume()`, `pm_schedule_suspend()`, `pm_runtime_barrier()`, `pm_runtime_enable()`, `__pm_runtime_disable()`, `pm_runtime_forbid()`, `pm_runtime_allow()`, `pm_runtime_set_autosuspend_delay()`, `__pm_runtime_use_autosuspend()`, `pm_runtime_force_suspend()`, and `pm_runtime_force_resume()`.

Internal control helpers include `rpm_idle()`, `rpm_suspend()`, `rpm_resume()`, `rpm_callback()`, `__pm_runtime_barrier()`, `rpm_get_suppliers()`, and `pm_runtime_work()`.

## Control flow
External callers enter through the `__pm_runtime_*` wrappers. Those wrappers adjust usage counts when requested, take `dev->power.lock`, and dispatch to `rpm_idle()`, `rpm_suspend()`, or `rpm_resume()`.

`rpm_suspend()` validates policy, handles autosuspend timer deferral, serializes against in-flight suspend/resume work, optionally queues async work, flips state to `RPM_SUSPENDING`, runs the resolved `runtime_suspend` callback, then finalizes `RPM_SUSPENDED`, updates parent `child_count`, services deferred resume, and nudges parent or suppliers toward idle.

`rpm_resume()` cancels conflicting pending work, waits or marks `deferred_resume` when another transition is active, resumes the parent when needed, runs the resolved `runtime_resume` callback, transitions to `RPM_ACTIVE`, updates `last_busy`, increments parent `child_count`, and queues an async idle reevaluation afterward.

Delayed work is split between `pm_runtime_work()` for queued requests and `pm_suspend_timer_fn()` for autosuspend or scheduled suspend expiry. Force-suspend/force-resume bypass the normal enabled state to align runtime PM state with system sleep transitions.

## Dependencies
The file depends on PM callback tables from PM domains, bus/class/type PM ops, and driver PM ops. It uses hrtimers, workqueues, wait queues, tracepoints in `trace/events/rpm.h`, device links for supplier handling, PM QoS for resume-latency checks, and wakeirq helpers in `wakeirq.c`.

## Integration points
`sysfs.c` exposes many of the fields managed here through `power/control`, `runtime_status`, autosuspend delay, and timing attributes. `wakeirq.c` hooks into suspend and resume paths through `dev_pm_enable_wake_irq_check()`, `dev_pm_disable_wake_irq_check()`, and `dev_pm_enable_wake_irq_complete()`. Device links tie this file into supplier runtime PM ordering. Driver-visible helpers in `include/linux/pm_runtime.h` land here.

## Risks
This code is highly concurrency-sensitive. It mixes atomic counters, `spin_lock_irq*`, wait queues, hrtimers, and async work, so misordered state updates can create stuck transitions or usage-count leaks. Parent/child and supplier accounting must stay balanced across every success and error path. Autosuspend logic is deliberately racy around `last_busy`, which is acceptable for policy but easy to misunderstand. The callback-resolution order also matters because PM domains override midlayers and drivers unless strict midlayer mode is set for force-suspend/resume.

## Test/build signals
Build signals are the exported symbols used widely by drivers and the trace hooks compiled from `trace/events/rpm.h`. Runtime behavior is observable through sysfs runtime PM attributes, warning paths like usage-count underflow or unbalanced enable/disable, and suspend/resume traces. Good validation targets are autosuspend expiry, async request ordering, parent-child propagation, supplier device-link activation, and force-suspend/force-resume behavior during system sleep.
