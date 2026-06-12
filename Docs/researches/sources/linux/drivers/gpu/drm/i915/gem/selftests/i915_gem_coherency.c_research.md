# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_coherency.c

## Purpose
This live selftest probes cache-domain coherency for a GEM object when values are written, overwritten, and read through CPU, GGTT, WC, and GPU access paths. It is intended to catch missing flushes, invalidations, or domain transitions.

## Important APIs/Data Structures
`struct context` carries the current GEM object and engine. The access-mode table `igt_coherency_mode[]` binds mode names to `set`, `get`, and validity callbacks. Accessors are `cpu_set()`, `cpu_get()`, `gtt_set()`, `gtt_get()`, `wc_set()`, `wc_get()`, and `gpu_set()`. Capability filters are `always_valid()`, `needs_fence_registers()`, and `needs_mi_store_dword()`.

## Control Flow
`i915_gem_coherency_live_selftests()` runs `igt_gem_coherency()`. The test selects a random UABI engine, powers it up, builds cacheline offsets, and iterates over overwrite, write, and read modes. For each prime-sized subset of cachelines it creates an internal object, writes stale inverse values, overwrites with expected random values, then reads via the selected read mode and reports mismatches.

## Dependencies
The file depends on GT PM and engine APIs, ring command emission, MI store-dword support, GGTT fence/iomap mapping, WC mappings, CPU page mapping via `kmap_local_page()`, random reordering, and prime-number iteration.

## Integration Points
It integrates directly with GEM object domain transitions: `i915_gem_object_prepare_read/write()`, `i915_gem_object_set_to_gtt_domain()`, `i915_gem_object_set_to_wc_domain()`, GGTT pinning, VMA active tracking, and request submission on an engine.

## Risks
Some modes are conditionally unavailable: GTT paths require fence registers and GPU paths require store-dword-capable engines. The GPU write path uses generation-specific MI command encoding, so command-stream changes can invalidate the test. The nested mode matrix can be expensive but focuses on one page.

## Test/Build Signals
Build signals include successful references to GT PM, ring, and GEM domain APIs. Runtime pass signals are successful `i915_live_subtests()` completion, no stale inverse values observed, and no errors from object mapping, GGTT pinning, or request creation.
