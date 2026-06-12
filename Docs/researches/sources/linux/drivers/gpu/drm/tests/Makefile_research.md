# Research: sources/linux/drivers/gpu/drm/tests/Makefile

## Purpose
This Makefile selects DRM KUnit test objects for the kernel build. It wires the DRM KUnit helper object behind its own config symbol and lists the DRM core test modules built when `CONFIG_DRM_KUNIT_TEST` is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_DRM_KUNIT_TEST_HELPERS)` adds `drm_kunit_helpers.o`.
- `obj-$(CONFIG_DRM_KUNIT_TEST)` adds atomic, bridge, cmdline parser, connector, damage, DP MST, exec, format, framebuffer, GEM SHMEM, HDMI state, managed, MM, modes, plane, probe, rect, sysfb, and fixp tests.
- `CFLAGS_drm_mm_test.o := $(DISABLE_STRUCTLEAK_PLUGIN)` disables the structleak plugin for the MM test object.

## Control Flow
There is no runtime control flow. During kbuild evaluation, enabled config symbols expand object lists into built-in or module targets. Individual test files register KUnit suites at runtime through their own `kunit_test_suite()` or `kunit_test_suites()` declarations.

## Dependencies
The file depends on kbuild syntax, the corresponding source files under `drivers/gpu/drm/tests`, and Kconfig symbols that decide whether tests and helpers are compiled.

## Integration Points
This is the build aggregation point for the DRM KUnit tests researched in this group. `drm_atomic_state_test.c`, `drm_atomic_test.c`, `drm_bridge_test.c`, `drm_client_modeset_test.c`, and `drm_cmdline_parser_test.c` are included here directly or indirectly through DRM test build configuration.

## Risks
Adding a test source without listing it here leaves it unbuilt. Removing or renaming a source without updating the object list breaks the build when KUnit tests are enabled. Per-object flags such as the structleak disable are easy to lose during refactors and may reintroduce false positives or build failures.

## Test/Build Signals
Build signals include `CONFIG_DRM_KUNIT_TEST=y/m` compiling the listed objects and `CONFIG_DRM_KUNIT_TEST_HELPERS` compiling the helper object. Runtime signals include the named KUnit suites appearing in KUnit output when DRM KUnit tests run.
