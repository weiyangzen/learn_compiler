# Research: sources/linux/drivers/gpu/drm/i915/selftests/i915_gem_evict.c

## Purpose
Tests i915 GEM/GGTT eviction behavior in mock and live environments, including full GGTT eviction, fixed-node eviction, cache-color constraints, VM eviction, overcommit, and context-allocation pressure.

## Important APIs/data structures
Helpers include `populate_ggtt()`, `unpin_ggtt()`, `cleanup_objects()`, `quirk_add()`, and `mock_color_adjust()`. Public entries are `i915_gem_evict_mock_selftests()` and `i915_gem_evict_live_selftests()`.

## Control flow
Mock tests fill the GGTT with pinned page objects, assert eviction fails while pinned, unpin and retry, test fixed target eviction, cache color neighbor behavior, full VM eviction, and overcommit failure. Live context test shrinks apparent GGTT space with unevictable nodes, allocates many contexts/requests per engine, expects busy eviction pressure, waits for idle, and cleans reserved nodes.

## Dependencies
Depends on GEM internal objects, GGTT/VM insertion and pinning, eviction APIs, mock GEM device, runtime PM, software fences, GT wait helpers, and selftest harnesses.

## Integration points
Mock tests run on a mock GEM device under runtime PM. Live tests run through GT live subtests and exercise request/context allocation under GGTT pressure.

## Risks
Tests mutate GGTT VM state and `ggtt->vm.mm.color_adjust`, so cleanup must restore state. Live pressure test only applies with full PPGTT and can be affected by GT wedging or idle wait failures.

## Test/build signals
Mock subtests are `igt_evict_something`, `igt_evict_for_vma`, `igt_evict_for_cache_color`, `igt_evict_vm`, and `igt_overcommit`; live subtest is `igt_evict_contexts`. Expected failures include `-ENOSPC` or `-EBUSY` in specific cases; unexpected errors print diagnostics.
