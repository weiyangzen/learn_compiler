# Research: sources/linux/drivers/gpu/drm/i915/Kconfig.profile

## Purpose
- Defines expert tuning defaults for i915 scheduling, timeout, busywait, and runtime-PM behavior.
- Provides compiled-in defaults that can often be overridden by sysfs or module/runtime controls.

## Important APIs/Data Structures
- Options include request timeout, foreign fence timeout, userfault autosuspend delay, heartbeat interval, preempt timeout, compute preempt timeout, max request busywait, stop timeout, and timeslice duration.
- Each option is an integer Kconfig value with millisecond, nanosecond, or jiffy-granularity semantics documented in help text.

## Control Flow
- There is no runtime flow here; selected values become build-time defaults consumed by i915 scheduling, hang detection, fence, PM, and engine management code.

## Dependencies
- Sourced from the main i915 Kconfig under an expert-visible profile-guided optimization menu.
- Assumes i915 runtime code exposes matching sysfs or module override paths for several settings.

## Integration Points
- Controls defaults for user request termination, unsignaled foreign fence progress, GGTT mmap autosuspend hysteresis, GPU heartbeat/hang detection, preemption, busywait polling, engine quiesce waits, and timeslicing.

## Risks
- Too-low timeouts can force-reset healthy long-running workloads or cause collateral failures.
- Disabling heartbeat or preempt timeouts can hide hangs and reduce automatic recovery.
- Defaults may be overridden per platform/engine at probe, so build-time values are not always final runtime values.

## Test/Build Signals
- Build verifies the Kconfig symbols exist for i915 runtime consumers.
- Runtime signals are sysfs defaults under DRM engine nodes, hang/reset behavior, scheduling latency, and workload progress under stress.
