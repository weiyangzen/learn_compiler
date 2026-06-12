# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_gem_gtt.c

## Purpose
Exercises i915 GGTT and PPGTT address-space allocation, insertion, reservation, eviction, page-table allocation, shrinker behavior, misaligned pin handling, and aperture page mapping. It provides both mock GGTT tests and live hardware tests for the GTT/VMA binding layer.

## Important APIs/Data Structures
- `fake_ops`, `fake_dma_object()`, `fake_get_pages()`: create shrinkable fake GEM objects backed by synthetic scatter-gather tables for allocator stress without real user buffers.
- `i915_address_space`, `i915_ppgtt`, `i915_ggtt`, `drm_mm_node`, `i915_vma`, `i915_vma_resource`: core objects under test.
- Hole exercisers: `lowlevel_hole()`, `fill_hole()`, `walk_hole()`, `pot_hole()`, `drunk_hole()`, `shrink_hole()`, `shrink_boom()`, `misaligned_pin()`.
- Entrypoints: `i915_gem_gtt_mock_selftests()` and `i915_gem_gtt_live_selftests()`.

## Control Flow
Mock tests create a mock GEM device, assign and initialize a mock GGTT, then run mock subtests for random hole walking, power-of-two placement, fill behavior, explicit reserve, and insert. Live tests run PPGTT and GGTT subtests through `i915_live_subtests()`. PPGTT tests allocate a per-process GTT and pass the whole address range into a selected exerciser; GGTT tests iterate sorted `drm_mm` holes and apply the same exercisers to each usable hole. Reserve/insert tests fill the GGTT, force evictions, then verify exact node placement and non-overlap invariants.

## Dependencies
Depends on GEM object helpers, region/LMEM helpers, mock context/device/GTT support, `intel_gtt`, `drm_mm`, runtime PM wakerefs, random ordering helpers from `i915_random`, and common selftest orchestration from `i915_selftest`/`igt_flush_test`.

## Integration Points
Registered in `i915_mock_selftests.h` as `gtt` and in `i915_live_selftests.h` as `gtt`. It directly validates APIs consumed by VMA binding, eviction, GGTT aperture mapping, page table allocation, and resource-backed VMA bind tracking.

## Risks
The tests intentionally fill large address spaces and allocate large fake objects; limits around RAM, `KMALLOC_MAX_SIZE`, and page-table stashes are important to avoid OOM or false failures. Address-space locking uses ww contexts and explicit `-EDEADLK` backoff paths. Runtime PM and GGTT write flushing must bracket hardware PTE updates correctly. Misplaced node checks can expose color-adjust, alignment, or eviction regressions.

## Test/Build Signals
Build failures indicate drift in GEM/GTT helper signatures. Runtime signals include `pr_err()` placement diagnostics, timeout messages from `IGT_TIMEOUT`, `-EINVAL` for allocator invariant failures, `-ENOMEM` for setup exhaustion, and live test failures through `i915_live_subtests()`.
