# Research: sources/linux/drivers/gpu/drm/i915/display/intel_frontbuffer.c

## Purpose
Tracks which GEM frontbuffers are currently associated with display planes and fans out invalidate/flush/flip notifications to display power-saving features that depend on frontbuffer idleness or content freshness.

## Important APIs/Data Structures
- Uses `struct intel_frontbuffer` fields `display`, atomic `bits`, and `flush_work`.
- Public APIs: `intel_frontbuffer_flip()`, `__intel_frontbuffer_invalidate()`, `__intel_frontbuffer_flush()`, `intel_frontbuffer_queue_flush()`, `intel_frontbuffer_init()`, `intel_frontbuffer_fini()`, and `intel_frontbuffer_track()`.
- Frontbuffer bits identify pipe/plane slots using definitions from the header.

## Control Flow
Invalidation records busy bits for command-stream origins, traces, and notifies PSR, DRRS, and FBC. Flush optionally performs display-parent dirtyfb flushing, filters command-stream busy bits, then calls `frontbuffer_flush()`, which skips still-busy slots and notifies TD, DRRS, PSR, and FBC. Flip clears stale busy bits for the old buffer and flushes with `ORIGIN_FLIP`. Queued flush holds a parent frontbuffer reference until work runs.

## Dependencies
Uses DRM GEM/logging, display tracing, DP/PSR, DRRS, FBC, TDF, parent frontbuffer reference/flush helpers, spinlocks, atomics, and workqueues.

## Integration Points
Called from fbdev dirty paths, GEM/CS rendering completion, plane flips, and framebuffer tracking updates. It is the central notification hub for FBC and PSR cache invalidation.

## Risks
Incorrect busy-bit filtering can restart caching before rendering completes or keep power-saving features disabled indefinitely. Atomic bit updates assume per-plane mutex ownership for individual bit lifetimes. Queued flush must balance parent frontbuffer references.

## Test/Build Signals
Runtime signals include tracepoints for invalidate/flush, FBC/PSR reactions to CPU/GPU writes and flips, no warnings from frontbuffer fini with nonzero bits, and correct dirtyfb flush behavior.
