# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/i915_gem_object.c

## Purpose
This file provides basic mock and live selftests for GEM object creation and huge fake object page lookup. It checks that shmem object creation works and that huge object page indexing wraps over the real backing pages correctly.

## Important APIs/Data Structures
The test functions are `igt_gem_object()` and `igt_gem_huge()`. The exported runners are `i915_gem_object_mock_selftests()` and `i915_gem_object_live_selftests()`. The live test uses `huge_gem_object()` and `i915_gem_object_get_page()` to compare page references.

## Control Flow
The mock runner creates a mock GEM device, runs the simple shmem allocation subtest, and destroys the device. The live runner creates a huge fake object with 509 real pages but a size larger than GGTT total, pins pages, then checks each logical page maps to the expected wrapped physical page.

## Dependencies
The file depends on the i915 selftest harness, huge GEM object helper, flush/mock device helpers, shmem GEM object creation, page pinning, and GT GGTT size metadata.

## Integration Points
It integrates with the mock GEM device lifecycle and with the live GEM object page-provider path for huge fake objects.

## Risks
The live huge-object test assumes the huge object helper intentionally aliases logical pages modulo the real page count. If huge-object semantics change, this page lookup check will need adjustment. The live path also depends on GGTT size being available from `to_gt(i915)->ggtt`.

## Test/Build Signals
Build signals are successful inclusion of huge object and mock GEM helpers. Runtime pass signals are successful mock shmem creation and no page lookup mismatch during the live huge-object scan.
