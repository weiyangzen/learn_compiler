# Research: sources/linux/drivers/gpu/drm/i915/i915_pmu.c

## Purpose
`i915_pmu.c` implements the Linux perf PMU frontend for i915 counters. It exposes engine busy/wait/semaphore time and device counters such as actual/requested frequency, interrupts, RC6 residency, and GT awake time through perf events and PMU sysfs attributes.

## Important APIs/data structures
- Public hooks are `i915_pmu_register`, `i915_pmu_unregister`, `i915_pmu_gt_parked`, and `i915_pmu_gt_unparked`.
- Perf callbacks include event init, add, del, start, stop, read, and destroy functions assigned to `pmu->base`.
- Config decoding helpers split `event->attr.config` into engine sample, engine class/instance, GT id, and non-engine counter id.
- `struct i915_pmu` holds PMU registration state, event enable masks/refcounts, hrtimer state, sampled global counters, RC6 sleep timestamps, IRQ count, and sysfs attribute storage.
- Per-engine PMU state is accessed through `engine->pmu.enable`, `engine->pmu.enable_count`, and `engine->pmu.sample`.
- Sysfs helpers build `format/i915_eventid` and an `events` group with supported global, per-GT, and per-engine event names.

## Control flow
- Registration initializes locks, the sampling hrtimer, RC6 baseline values, PMU name, event attributes, base perf callbacks, and calls `perf_pmu_register`. Unregistration flips `registered` false, cancels the timer, unregisters with perf, and frees dynamic attributes.
- Event init rejects wrong PMU types, sampled events, branch stacks, negative CPUs, unsupported engine samples, unsupported counters, or unavailable GT ids. Parentless events take a DRM device reference released by `i915_pmu_event_destroy`.
- Event enable increments global and per-engine refcounts under `pmu->lock`, sets enable bits, starts the timer if needed, and snapshots the current counter into `event->hw.prev_count`.
- Event disable decrements the same refcounts, clears bits when the last listener leaves, and may stop the timer when no timer-backed events remain.
- The hrtimer callback computes elapsed nanoseconds, samples each unparked GT, and reschedules at the fixed 200 Hz period while `timer_enabled` remains true.
- Engine sampling reads ring state registers for older paths unless software busy stats are available. Frequency sampling accumulates MHz * microseconds style values, later divided to report MHz.
- RC6 reads use live residency when awake and approximate residency from `sleep_last` when parked/suspended, while preserving monotonic reported values.

## Dependencies
- Uses Linux perf core, hrtimers, spinlocks, runtime PM, sysfs attribute helpers, and allocation helpers.
- Depends on i915 GT, engine, engine PM, engine user lookup, ring register definitions, RC6, RPS, GT PM, and DRM print/device reference APIs.
- Uses UAPI perf config encodings from `i915_drm.h` through `i915_pmu.h`.

## Integration points
- The i915 driver calls register/unregister during device lifecycle when `CONFIG_PERF_EVENTS` is enabled.
- GT park/unpark notifications call the exported hooks to update RC6 baselines, unparked GT mask, and timer state.
- Interrupt accounting updates `pmu->irq_count` outside this file.
- Userspace discovers event encodings through PMU sysfs and opens them with `perf_event_open`.

## Risks
- Timer sampling should avoid perturbing GPU power state; frequency sampling intentionally avoids forcewake for actual frequency reads.
- Refcount and enable-mask correctness is critical because multiple perf clients may observe the same event concurrently.
- Gen7 exclusive MMIO access requires uncore locking to avoid hardware hangs.
- RC6 residency is partly estimated while parked, so monotonicity and suspend/resume behavior are sensitive to `sleep_last` handling.
- Dynamic sysfs attribute allocation has several failure paths and must free attribute names and backing arrays consistently.

## Test/build signals
- Build coverage requires `CONFIG_PERF_EVENTS`; otherwise only inline stubs from the header are used.
- Runtime signals include a registered PMU named `i915` or `i915_<device>`, populated `format` and `events` sysfs groups, successful `perf stat -e i915/.../` reads, and correct unregister without callbacks after `registered` becomes false.
- Tests should cover unsupported config rejection, multi-client enable/disable refcounts, GT park/unpark transitions, RC6 monotonic reads, engine busy stats paths, and DGFX PMU naming.
