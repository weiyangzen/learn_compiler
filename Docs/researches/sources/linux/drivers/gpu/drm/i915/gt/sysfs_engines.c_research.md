# Research: sources/linux/drivers/gpu/drm/i915/gt/sysfs_engines.c

## Purpose
This file creates per-engine sysfs entries under the DRM device for engine identity, capabilities, and tunable scheduling/health parameters.

## Important APIs/Data Structures
`struct kobj_engine` embeds a `kobject` and points to `struct intel_engine_cs`. Attribute handlers expose `name`, `class`, `instance`, `mmio_base`, `capabilities`, `known_capabilities`, `max_busywait_duration_ns`, `timeslice_duration_ms`, `stop_timeout_ms`, `preempt_timeout_ms`, and `heartbeat_interval_ms`. `intel_engines_add_sysfs()` is the public setup entry point.

## Control Flow
Setup creates the top-level `engine` kobject, iterates UABI engines, creates one kobject per engine, installs common files, conditionally installs timeslice/preempt files, and creates a `.defaults` child with read-only defaults. Store handlers parse numeric input, clamp it through engine-specific helpers, reject out-of-range values, then update engine properties and relevant timers.

## Dependencies
It depends on Linux kobject/sysfs APIs, i915 engine properties, execlists timers, heartbeat helpers, capability bit definitions, and timer utility helpers.

## Integration Points
The exported sysfs tree is user/admin facing and reflects UABI-visible engines. Runtime writes feed back into engine scheduling, busywait, reset-stop, preemption, and heartbeat behavior.

## Risks
Sysfs setup is best-effort; failures warn but do not abort driver initialization. Store paths must validate input strictly because they alter live scheduling behavior. Capability string formatting must fit within a page and handle unknown bits.

## Test/Build Signals
Build signal is successful linkage of `intel_engines_add_sysfs()`. Runtime signals include visible `/sys/.../engine/<name>/` files, accepted writes within clamp ranges, `-EINVAL` for invalid tunables, and warnings if sysfs creation fails.
