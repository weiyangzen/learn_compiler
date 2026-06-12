# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_heartbeat.h

## Purpose
This header declares the public heartbeat control API for engines and GT-wide heartbeat park/unpark operations.

## Important APIs/Data Structures
- `intel_engine_init_heartbeat()` initializes delayed work.
- `intel_engine_set_heartbeat()` changes the interval.
- `intel_engine_park_heartbeat()` and `intel_engine_unpark_heartbeat()` control one engine.
- `intel_gt_park_heartbeats()` and `intel_gt_unpark_heartbeats()` control all GT engines.
- `intel_engine_pulse()` forces a barrier-priority heartbeat.
- `intel_engine_flush_barriers()` submits a pulse to flush idle barriers.

## Control Flow
The header contains declarations only. Implementation in `intel_engine_heartbeat.c` schedules delayed work, creates kernel requests, and handles hang detection.

## Dependencies
- Forward-declares `intel_engine_cs` and `intel_gt`.
- Consumers include engine PM, debug, reset, or sysfs-style control code that needs heartbeat operations.

## Integration Points
- Engine PM calls park/unpark helpers on runtime suspend/resume transitions.
- Engine property controls call `intel_engine_set_heartbeat()`.
- Reset and diagnostic paths can force pulses or flush barriers.

## Risks
- Callers must hold or acquire suitable engine PM references when forcing pulses, as required by implementation.
- Disabling heartbeat is only valid when reset/preemption support can handle it.

## Test/Build Signals
- Compile checks validate API users.
- Runtime validation is provided by heartbeat selftests in the implementation file.
