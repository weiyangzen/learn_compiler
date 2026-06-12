# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_timeline.h

## Purpose
`intel_timeline.h` declares the public timeline API and inline helpers for reference counting, syncmap dependency tracking, creation, pinning, sequence allocation, HWSP reads, and GT timeline debug output.

## Important APIs/data structures
- Creation declarations: `__intel_timeline_create()`, `intel_timeline_create()`, and `intel_timeline_create_from_engine()`.
- Reference helpers: `intel_timeline_get()` and `intel_timeline_put()`.
- Sync helpers: `__intel_timeline_sync_set()`, `intel_timeline_sync_set()`, `__intel_timeline_sync_is_later()`, and `intel_timeline_sync_is_later()`.
- Lifecycle declarations: pin, enter, get seqno, exit, unpin, reset seqno, read HWSP, GT init/fini, and GT show.
- `intel_timeline_is_last()` checks whether a request is the last in a timeline request list.

## Control flow
The header provides inline reference and syncmap operations. The normal request path pins a timeline, enters it under `tl->mutex`, obtains a seqno, appends/submits requests, exits as construction ends, and unpins when appropriate. Debug and semaphore paths use the HWSP and list helpers.

## Dependencies
It includes Linux lockdep, `i915_active.h`, list utilities, `i915_syncmap.h`, and `intel_timeline_types.h`. It forward declares `struct drm_printer`.

## Integration points
The header is used by request construction, engine submission setup, GT initialization/teardown, debug output, and selftests. Sync helpers provide the interface between timeline ordering and DMA fence dependency tracking.

## Risks
The inline sync helpers manipulate `tl->sync` through pointer-to-pointer APIs; callers must hold the timeline serialization expected by the surrounding request code. `intel_timeline_is_last()` uses RCU list semantics, so callers need appropriate protection.

## Test/build signals
The header declares `I915_SELFTEST_DECLARE(int intel_timeline_pin_map(...))`, with implementation/export in `intel_timeline.c`. Compilation of timeline users validates the API contract.
