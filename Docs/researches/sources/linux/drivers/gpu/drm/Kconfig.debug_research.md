# Research: sources/linux/drivers/gpu/drm/Kconfig.debug

## Purpose

`Kconfig.debug` defines DRM-specific debugging, warning, header-test, memory-manager debug, and KUnit test options. It is sourced from the main DRM Kconfig inside the DRM debugging submenu.

## Important APIs/Data Structures

Key symbols include `DRM_USE_DYNAMIC_DEBUG`, `DRM_WERROR`, `DRM_HEADER_TEST`, `DRM_DEBUG_MM`, `DRM_KUNIT_TEST_HELPERS`, `DRM_KUNIT_TEST`, `DRM_TTM_KUNIT_TEST`, `DRM_SCHED_KUNIT_TEST`, and `DRM_EXPORT_FOR_TESTS`.

These symbols do not define C APIs directly, but they control compile flags, test-only export behavior, header self-test targets, and inclusion of KUnit test modules.

## Control Flow

When the main DRM Kconfig sources this file, options become visible only under the surrounding DRM debug menu. Selected test options pull in required helpers such as `DRM_BUDDY`, display helpers, exec helpers, shmem helpers, sysfb helpers, and `DRM_EXPORT_FOR_TESTS` when needed for modular tests.

## Dependencies

Dependencies include `DRM`, `EXPERT`, `BROKEN`, `DYNAMIC_DEBUG`, `JUMP_LABEL`, `STACKTRACE_SUPPORT`, `STACKDEPOT`, `DEBUG_KERNEL`, `KUNIT`, `MMU`, `UML`, `COMPILE_TEST`, and `PRIME_NUMBERS`.

## Integration Points

`DRM_WERROR` feeds `subdir-ccflags-$(CONFIG_DRM_WERROR)` in `drm/Makefile`. `DRM_HEADER_TEST` feeds the Makefile's `hdrtest` targets. KUnit options integrate with DRM tests under the DRM test directories and may enable helper modules for tests that need mock KMS, bridge, TTM, scheduler, or buddy behavior.

## Risks

Debug/test symbols can substantially alter build behavior. `DRM_WERROR` can turn warnings into hard failures, `DRM_HEADER_TEST` is marked broken and may expose incomplete header independence, and memory-manager debug options add tracking overhead. Test-only exports must remain guarded so production builds do not grow unnecessary symbol surface.

## Test/Build Signals

Expected signals include stricter DRM compilation with `CONFIG_DRM_WERROR`, header test targets under `CONFIG_DRM_HEADER_TEST`, extra allocation diagnostics with `CONFIG_DRM_DEBUG_MM`, and KUnit test modules compiling and running under the selected DRM test symbols.
