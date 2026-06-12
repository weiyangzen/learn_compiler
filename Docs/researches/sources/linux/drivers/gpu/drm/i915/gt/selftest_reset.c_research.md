# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_reset.c

## Purpose
This file provides live selftests for i915 GT reset primitives. It checks global reset, wedged-device recovery, stolen-memory preservation, and whether global and engine resets can run in atomic contexts.

## Important APIs/data structures
- `intel_reset_live_selftests()` is the exported entry point.
- `__igt_reset_stolen()` snapshots stolen memory CRCs before reset and compares them after reset.
- Reset subtests include `igt_global_reset()`, `igt_wedged_reset()`, `igt_atomic_reset()`, and `igt_atomic_engine_reset()`.
- Uses `igt_atomic_phases`, `igt_global_reset_lock()`, `reset_prepare()`, `reset_finish()`, `intel_gt_reset_all_engines()`, and `__intel_engine_reset_bh()`.

## Control flow
The entry point skips GTs without GPU reset support and fails immediately if already wedged. Stolen-memory tests map each stolen page through the GGTT error-capture slot, optionally initialize unused pages, calculate CRCs, perform device or engine reset, and check unused memory was not clobbered beyond the stolen bias. Global reset verifies reset counters advance. Wedged reset marks the GT wedged and then confirms a full reset clears it.

Atomic tests take GT PM, lock global reset, force a clean baseline reset, then invoke reset routines inside each atomic phase. Engine atomic reset disables the scheduler tasklet around `__intel_engine_reset_bh()` and restores it afterward.

## Dependencies
- i915 stolen memory, GGTT mapping, reset internals, uncore/runtime PM, GPU commands, and memory-copy helpers.
- Selftest helpers for reset locking, atomic sections, and spinners.
- Linux CRC32 and WC IO mapping APIs.

## Integration points
- Validates low-level reset APIs used by hangcheck, error handling, and recovery code.
- Stolen-memory checks protect firmware/reserved memory regions from reset side effects.
- Atomic reset coverage supports paths that must be callable under interrupt-like constraints.

## Risks
- Directly maps stolen memory and writes unused pages; mistakes could corrupt reserved regions.
- Atomic tests manipulate tasklets and bottom halves, so incorrect ordering can deadlock.
- GuC submission skips KMD engine atomic reset coverage because reset ownership changes.

## Test/build signals
- Build signal: depends on reset internals and stolen-memory helpers.
- Runtime success includes incremented reset counters, cleared wedged state after reset, no severe stolen-memory clobber above `I915_GEM_STOLEN_BIAS`, and zero errors from all atomic reset phases.
