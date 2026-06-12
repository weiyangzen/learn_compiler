# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_requests.c

## Purpose
This file implements GT and engine request retirement support, periodic retirement work, submission flushing before idle waits, and watchdog cancellation of expired requests.

## Important APIs/data structures
Exports include `intel_engine_add_retire`, `intel_engine_init_retire`, `intel_engine_fini_retire`, `intel_gt_retire_requests_timeout`, `intel_gt_init_requests`, `intel_gt_park_requests`, `intel_gt_unpark_requests`, `intel_gt_fini_requests`, and `intel_gt_watchdog_work`. It uses GT active timelines, per-engine `retire_work`, `engine->retire`, delayed GT `requests.retire_work`, and `gt->watchdog.list`.

## Control flow
Per-engine retirement queues timelines with a tagged pointer list and schedules work. The worker trylocks each timeline, retires completed requests, and releases timeline refs. GT retirement flushes submission if awake, walks active timelines under the timelines lock, optionally waits on the last request fence, retires requests, removes inactive timelines, frees deferred timelines, and returns remaining timeout or busy status. Unpark schedules periodic retirement; park/fini cancel work. Watchdog work cancels incomplete requests after reporting fence identity.

## Dependencies
It depends on `intel_gt.h`, `intel_gt_pm.h`, `intel_gt_requests.h`, i915 requests/timelines, engine heartbeat, execlists submission, and workqueues.

## Integration points
GT PM unpark/park controls periodic retirement. `intel_gt_wait_for_idle()` uses the timeout retirement path. Engines call the per-engine APIs when idle timelines need cleanup.

## Risks
Timeline locking is deliberately trylock-based to avoid blocking under spinlock; busy timelines must be retried. Tagged pointer handling in `add_retire()` must preserve low-bit state. Watchdog cancellation must hold request refs from the lockless list.

## Test/build signals
Build coverage validates request/timeline APIs. Runtime signals include timely request retirement, idle waits completing, no `GEM_BUG_ON(engine->retire)`, and watchdog notices only for real expired fences.
