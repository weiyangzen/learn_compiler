# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_engine_heartbeat.c

## Purpose
Live selftests and helper controls for i915 engine heartbeat behavior, especially idle barrier flushing, heartbeat pulse behavior, and disabling heartbeat work.

## Important APIs/Data Structures
- `intel_heartbeat_live_selftests()`: registers heartbeat live subtests.
- `st_engine_heartbeat_disable()`, `st_engine_heartbeat_enable()`: test helpers that disable/restore heartbeat while holding PM.
- `st_engine_heartbeat_disable_no_pm()`, `st_engine_heartbeat_enable_no_pm()`: variants that avoid holding a wakeref.
- `struct pulse`: small `i915_active` wrapper used to test idle barrier retirement.
- `__live_idle_pulse()`: common barrier/pulse verification helper.

## Control Flow
`live_idle_flush()` and `live_idle_pulse()` iterate engines, disable heartbeat, create a `pulse` active object, preallocate and acquire an idle barrier, then invoke either `intel_engine_flush_barriers()` or `intel_engine_pulse()`. The tests confirm barrier tasks drain, the kernel timeline syncs, and the active object becomes idle.

`live_heartbeat_off()` runs only when heartbeat support and preemption are available. It forces heartbeat work to run, disables heartbeat through `intel_engine_set_heartbeat(engine, 0)`, flushes delayed work, verifies no heartbeat remains pending or allocated, and restores defaults.

The suite temporarily raises hangcheck behavior, runs GT live subtests, then restores the original module parameter.

## Dependencies
- Engine heartbeat and request APIs, GT request synchronization, active object barriers, dma fences, delayed work, and PM wakerefs.
- `i915_selftest.h` and selftest subtest registration.
- Header declarations in `selftest_engine_heartbeat.h`.

## Integration Points
- Other live selftests use the exported `st_engine_heartbeat_*` helpers to quiet heartbeat while they create deliberate stalls.
- Heartbeat tests validate the idle-barrier mechanisms used by context lifetime and PM paths.

## Risks
- Heartbeat and barrier behavior is timing-sensitive; slow hardware can expose timeout assumptions.
- Disabling heartbeat incorrectly can mask real hangs or leave delayed work parked.
- PM-holding and no-PM helper variants are intentionally different; using the wrong one can affect engine-idle assertions in callers.

## Test/Build Signals
- Failures report missing heartbeat pulse, heartbeat still running, heartbeat allocation not released, or idle tasks not flushed.
- Build errors indicate drift in heartbeat, active, or PM helper APIs.
- `intel_engine_dump()` output is used for failure diagnostics.
