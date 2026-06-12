# Research: sources/linux/drivers/gpu/drm/ttm/tests/Makefile

## Purpose
This Makefile selects the KUnit test objects for the DRM TTM subsystem. It is only active when `CONFIG_DRM_TTM_KUNIT_TEST` is enabled by the parent TTM build.

## Important APIs/Data Structures
The single important Kbuild variable is `obj-$(CONFIG_DRM_TTM_KUNIT_TEST)`. It lists test objects for TTM device setup, page pool behavior, resource handling, translation tables, buffer objects, buffer-object validation, the mock manager, and shared KUnit helpers.

## Control Flow
When Kbuild evaluates this directory with `CONFIG_DRM_TTM_KUNIT_TEST` enabled, it compiles and links all listed test objects. When the config symbol is disabled, none of these tests are built. The parent `drivers/gpu/drm/ttm/Makefile` is responsible for descending into this directory.

## Dependencies
The file depends on KUnit infrastructure, the TTM core objects, and local helper/mock sources in the same tests directory. The tests rely on `ttm_mock_manager.o` and `ttm_kunit_helpers.o` as common support for multiple suites.

## Integration Points
This Makefile is the build bridge between TTM code and kernel KUnit execution. It pairs with the local `.kunitconfig` and test source files, enabling targeted subsystem validation without building unrelated DRM tests.

## Risks
Because every object is guarded by one config symbol, there is no per-suite granularity. Missing helper symbols or source renames will fail the whole TTM KUnit test build. Test-only mock manager code must stay synchronized with TTM resource-manager interfaces.

## Test/Build Signals
With `CONFIG_DRM_TTM_KUNIT_TEST=y/m`, Kbuild should compile `ttm_device_test.o`, `ttm_pool_test.o`, `ttm_resource_test.o`, `ttm_tt_test.o`, `ttm_bo_test.o`, `ttm_bo_validate_test.o`, `ttm_mock_manager.o`, and `ttm_kunit_helpers.o`. Successful KUnit execution should report these TTM suites rather than only compiling them.
