# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_mman.c

## Purpose
This live selftest file validates GEM memory mapping behavior: partial tiled GGTT views, mmap offset allocation exhaustion, WC/GTT/default mmap correctness, migration of mmaped objects between memory regions, CPU access through mappings, GPU visibility, and revocation of page-table entries.

## Important APIs/Data Structures
`struct tile` describes tiling width, height, stride, size, swizzling, and tiling mode. Major helpers include `tiled_offset()`, `check_partial_mapping()`, `check_partial_mappings()`, `setup_tile_size()`, `make_obj_busy()`, `assert_mmap_offset()`, `__igt_mmap()`, `__igt_mmap_migrate()`, `__igt_mmap_access()`, `__igt_mmap_gpu()`, and `__igt_mmap_revoke()`. The exported entry point is `i915_gem_mman_live_selftests()`.

## Control Flow
The subtest table runs partial tiling, smoke tiling, mmap-offset exhaustion, basic mmap, mmap migration, mmap access, revoke, and GPU mmap tests. The tiling tests build partial GGTT views and verify byte layout. Offset exhaustion manipulates the DRM mmap offset manager. Basic mmap tests set/check data through GTT and WC mappings. Migration tests fill mappable regions, make objects evictable or unfaultable according to flags, migrate placements, and validate faults/access. Revoke tests prefault ranges, then check present and absent PTE states.

## Dependencies
The file depends on GEM internal, LMEM, region, TTM, TTM move, GT engine PM, GT migration, GGTT mapping, VMA offset management, page-table walking, reset helpers, mmap helpers, random and prime-number helpers, and huge GEM objects.

## Integration Points
It integrates with user mmap offset allocation, GEM object mmap type support, GGTT partial views, memory-region migration, page-fault handling, CPU page-table revocation, and GPU request visibility of mmaped writes.

## Risks
The tests require a current `mm`; the entry point temporarily borrows `active_mm` for kernel threads. Results depend on hardware mappable aperture size, LMEM availability, TTM migration behavior, fence/busy-object timing, and correct PTE walking. Exhaustion tests intentionally perturb the mmap offset manager and must restore state.

## Test/Build Signals
Build signals include all mmap, migration, and page-table walk APIs resolving. Runtime pass signals are all eight live subtests returning zero, no tiled-layout mismatches, no unexpected mmap offset allocation, correct migration/access data patterns, and expected PTE present/absent transitions after revoke.
