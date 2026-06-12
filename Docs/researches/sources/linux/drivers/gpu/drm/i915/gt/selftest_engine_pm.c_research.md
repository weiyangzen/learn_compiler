# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_engine_pm.c

## Purpose
Live engine PM selftests covering timestamp consistency, engine busy-time accounting, and correctness of engine PM get/put behavior from atomic contexts.

## Important APIs/Data Structures
- `live_engine_pm_selftests()`: suite entry called by the engine selftest dispatcher.
- `__measure_timestamps()` and `__live_engine_timestamps()`: compare ring timestamp, context timestamp, and wall-clock deltas.
- `live_engine_busy_stats()`: validates idle and busy accounting using an `igt_spinner`.
- `live_engine_pm()`: exercises PM wakeref get/put from normal and atomic selftest phases.
- Command emit helpers `emit_wait()`, `emit_store()`, and `emit_srm()` build small MI command sequences.
- `trifilter()` reduces timing noise over five samples.

## Control Flow
Timestamp tests run on gen8+ engines, disable heartbeat, create a context, emit a request that stores ring and context timestamps around a CPU-controlled semaphore wait, then compare filtered GPU timestamp deltas with measured wall time and with each other.

Busy-stats tests ensure the GT is idle, measure near-zero idle busy time, run a spinner request, wait until the engine reports increased busy time, then verify measured busy time is close to elapsed time. GuC mode has an extra polling helper because busy stats may update after execution starts.

The PM test iterates engine and atomic phase combinations. It wakes an engine, calls `intel_engine_pm_get_if_awake()` inside the phase's critical section, releases wakerefs asynchronously, flushes PM work, and checks both engine and GT return to idle.

## Dependencies
- Engine PM, timestamp registers, GPU command opcodes, GT clock conversion utilities.
- Heartbeat test helpers to suppress interference.
- `igt_atomic`, `igt_flush_test`, and `igt_spinner` selftest helpers.
- GT print and tracing diagnostics.

## Integration Points
- Registered through `selftest_engine.c` via `live_engine_pm_selftests()`.
- Validates PM and stats behavior relied on by scheduling, runtime power management, and performance reporting.

## Risks
- Timing thresholds can be sensitive to interrupts, scheduler latency, GuC update timing, or unstable clocks.
- The tests deliberately disable heartbeat and spin engines; cleanup must always end spinners and restore heartbeat.
- Atomic-context PM paths are lockdep-sensitive and may fail only under particular debug configurations.

## Test/Build Signals
- Runtime logs include elapsed, context timestamp, and ring timestamp values.
- Failures report timestamp mismatch, busyness while sleeping, inaccurate busy time while spinning, PM get-if-awake failure, or GT failing to idle.
- Build signals include changed MI command encodings, clock utility APIs, or PM wakeref APIs.
