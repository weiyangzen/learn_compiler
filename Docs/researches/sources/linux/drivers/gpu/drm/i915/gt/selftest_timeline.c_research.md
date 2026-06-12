# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_timeline.c

## Purpose
This file tests i915 timeline synchronization and hardware status page breadcrumb allocation. It includes mock tests for HWSP cacheline reuse and sync-map behavior plus live tests for timeline writes, HWSP wrapping, delayed GPU reads, seqno rollover, and HWSP recycling.

## Important APIs/data structures
- `intel_timeline_mock_selftests()` runs mock tests; `intel_timeline_live_selftests()` runs live GT tests.
- `selftest_tl_pin()` wraps timeline pinning under a GEM WW context.
- `struct mock_hwsp_freelist` tracks allocated HWSP cachelines in a radix tree to detect duplicate allocation.
- `struct __igt_sync` defines sync-map sequence expectations.
- `struct hwsp_watcher` holds a request that reads timeline HWSP values later on the GPU.
- Helpers include `checked_tl_write()`, `emit_ggtt_store_dw()`, `intel_timeline_read_hwsp()`, and `wrap_timeline()`.

## Control flow
Mock tests create many timelines, pin them, record their HWSP cachelines, shuffle/free/reallocate them, and assert no duplicate cacheline allocation. Sync tests exercise `__intel_timeline_sync_is_later()` and `__intel_timeline_sync_set()` across many context IDs and seqno wrap cases, while `bench_sync()` prints insertion/lookup timings.

Live tests create thousands of timelines and issue GPU writes to each breadcrumb slot, either engine-by-engine or alternating engines, then verify stored values. Wrap and read tests force timeline seqno values near overflow, ensure old HWSP slots remain valid for delayed GPU reads, and validate before/after comparisons. Rollover tests simulate kernel and user timeline sequence wrapping, and recycle tests repeatedly create a single timeline, write, wait, verify, and release.

## Dependencies
- i915 timeline, request, context, engine PM/heartbeat, ring, GT request retirement, GGTT/GEM object mapping, and GPU command emission.
- Selftest mock GEM device/timeline, random helpers, software fences, flush tests, and prime-number iteration.

## Integration points
- Validates breadcrumb storage used by request completion and cross-engine synchronization.
- Exercises timeline sync maps that track foreign fence progress by context ID.
- Tests delayed HWSP reads across sequence wrap, an important integration point for GPU-side waits and foreign request dependencies.

## Risks
- Tests deliberately force seqno wrap and manually adjust timeline state; mistakes can leave inconsistent request/timeline bookkeeping.
- Watcher requests juggle timeline mutex ownership to model delayed reads, making lock ordering sensitive.
- Large timeline counts and ring-size-dependent loops can expose memory pressure or timing sensitivity on smaller systems.

## Test/build signals
- Build signal: requires mock and live selftest infrastructure plus timeline internals.
- Runtime success includes no duplicate HWSP cachelines, correct sync-map pass/fail expectations, all breadcrumb writes matching expected values, successful wrap/rollover completion, and clean `igt_flush_test()` results.
