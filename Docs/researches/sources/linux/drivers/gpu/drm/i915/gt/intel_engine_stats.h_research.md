# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_engine_stats.h

## Purpose
This header provides inline helpers for execlists engine busy-time accounting. It records when contexts enter and leave an engine and maintains active counts plus accumulated time with seqlock protection for PMU readers.

## Important APIs/Data Structures
- `intel_engine_context_in(struct intel_engine_cs *engine)` starts or nests an active interval.
- `intel_engine_context_out(struct intel_engine_cs *engine)` ends or unnests an active interval and accumulates elapsed time.
- Uses `engine->stats.execlists.active`, `start`, `total`, and `lock`.

## Control Flow
On context-in, if the engine is already active, the active nesting count is incremented. Otherwise interrupts are disabled locally, the seqlock writer begins, `start` is set to `ktime_get()`, active count becomes nonzero, and the seqlock writer ends. Context-out decrements nested activity or, for the final active context, records elapsed time into `total` under the same seqlock and local IRQ protection.

## Dependencies
- Linux atomic, ktime, and seqlock headers.
- `intel_engine.h` for `struct intel_engine_cs`.
- `i915_gem.h` for `GEM_BUG_ON()`.

## Integration Points
- Used by execlists scheduling paths to feed engine busyness reporting.
- PMU readers can sample stats safely from hardirq context due to seqlock protocol.
- `intel_engine_get_busy_time()` in `intel_engine_cs.c` exposes accumulated busyness through backend hooks.

## Risks
- Active count imbalance corrupts busy-time accounting and triggers debug assertions.
- Writer serialization is assumed; adding concurrent writers would require more locking.
- Time accounting only tracks execlists stats, not every submission backend uniformly.

## Test/Build Signals
- `GEM_BUG_ON(!stats->active)` catches context-out underflow.
- PMU/busyness tests and engine runtime dumps reveal accounting regressions.
