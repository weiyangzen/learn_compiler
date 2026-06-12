# Research: sources/linux/drivers/gpu/drm/ttm/Makefile

## Purpose
This Makefile defines how the DRM TTM memory-management subsystem is built. It aggregates the core translation table maps and buffer-object/resource-management implementation into the `ttm.o` composite object and optionally descends into the KUnit tests directory.

## Important APIs/Data Structures
The important build variables are `ttm-y`, `ttm-$(CONFIG_AGP)`, `obj-$(CONFIG_DRM_TTM)`, and `obj-$(CONFIG_DRM_TTM_KUNIT_TEST)`. The composite object includes translation-table handling, buffer objects, VM integration, module setup, execbuf utilities, range/resource/system managers, pools, device setup, and backup handling. `ttm_agp_backend.o` is conditionally linked when AGP support is enabled.

## Control Flow
Kbuild first collects the object list in `ttm-y`. If `CONFIG_AGP` is enabled, it appends `ttm_agp_backend.o`. If `CONFIG_DRM_TTM` is enabled, Kbuild links those objects into `ttm.o` and includes it in the kernel or module according to the config state. If `CONFIG_DRM_TTM_KUNIT_TEST` is enabled, Kbuild also enters `tests/`.

## Dependencies
The file depends on Kbuild composite-object semantics and the kernel configuration symbols `CONFIG_DRM_TTM`, `CONFIG_AGP`, and `CONFIG_DRM_TTM_KUNIT_TEST`. It assumes all listed `.o` files are present in the same directory except the tests subdirectory.

## Integration Points
TTM is a shared DRM subsystem used by multiple GPU drivers for buffer-object placement, memory resource managers, page pools, and VM integration. The `tests/` integration exposes subsystem KUnit coverage when configured.

## Risks
Build ordering is implicit in the object list; removing or renaming an object breaks the composite link. Optional AGP code is only compiled when `CONFIG_AGP` is set, so AGP-specific regressions require that configuration. KUnit tests are completely omitted unless `CONFIG_DRM_TTM_KUNIT_TEST` is enabled.

## Test/Build Signals
`CONFIG_DRM_TTM=y/m` should produce `ttm.o` from the listed object set. `CONFIG_AGP=y/m` should add `ttm_agp_backend.o`. `CONFIG_DRM_TTM_KUNIT_TEST=y/m` should cause the sibling test Makefile to build test objects.
