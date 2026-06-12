# Research: sources/linux/drivers/gpu/drm/i915/display/intel_tdf.h

## Purpose
Defines the display-facing Transient Data Flush interface. The comments explain that Xe2+ display flips may require flushing transient cache entries when special L3:XD caching modes are used for display surfaces because the display engine is not coherent with CPU/GPU caches.

## Important APIs/Data Structures
- `intel_td_flush(struct intel_display *display)` is the single public API.
- In `I915` builds it is an inline no-op.
- In non-`I915` builds it is declared for an external implementation.
- `struct intel_display` is forward declared.

## Control Flow
No runtime control flow exists in the header. Compile-time selection decides whether callers get a no-op inline or link to a real implementation.

## Dependencies
- Depends only on the forward-declared `struct intel_display`.
- The behavior is tied to display flip/cache-coherency policy outside this file.

## Integration Points
- Intended to be called by display flip or scanout-transition paths that must ensure transient cache data is visible to the display engine.
- Splits i915 and Xe behavior: i915 currently has no action, while non-i915 can provide the Xe2+ flush implementation.

## Risks
- Treating the i915 no-op as generally safe on hardware that needs TDF would risk stale scanout contents.
- Forgetting to provide the non-i915 implementation causes link failures.
- Overusing a real flush implementation in hot paths could hurt flip latency.

## Test/Build Signals
- Build both i915 and non-i915 configurations to catch missing implementation or header mismatch.
- Runtime signals for a real implementation would be display corruption or stale frames around flips using cache modes that require transient-data flushing.
