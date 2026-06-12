# Research: sources/linux/drivers/gpu/Kconfig

## Purpose

This Kconfig fragment defines the generic GPU buddy allocator options. It provides the hidden allocator symbol used by GPU/DRM memory managers and an optional KUnit test symbol for allocator validation.

## Important APIs/Data Structures

`CONFIG_GPU_BUDDY` is a boolean feature switch for the page-based GPU buddy allocator implemented in `drivers/gpu/buddy.c`. `CONFIG_GPU_BUDDY_KUNIT_TEST` is a tristate test option gated by `GPU_BUDDY` and `KUNIT`, with `KUNIT_ALL_TESTS` support.

## Control Flow

Kconfig selection is declarative. Drivers or helper subsystems select `GPU_BUDDY`; when enabled, the top-level GPU Makefile can build `buddy.o`. If KUnit is enabled and tests are requested, `GPU_BUDDY_KUNIT_TEST` enables the allocator's unit test target elsewhere in the tree.

## Dependencies

The allocator symbol has no explicit dependencies in this file. The test symbol depends on `GPU_BUDDY && KUNIT` and defaults to `KUNIT_ALL_TESTS`.

## Integration Points

`CONFIG_DRM_BUDDY` in the DRM Kconfig selects `GPU_BUDDY`, connecting DRM's allocator wrapper to the generic GPU allocator. The Makefile in the same directory consumes `CONFIG_GPU_BUDDY`.

## Risks

Because `GPU_BUDDY` is a hidden bool, build breakage usually appears through selecting subsystems rather than direct user configuration. Test coverage depends on KUnit being enabled; without it, only compile/runtime users validate allocator behavior.

## Test/Build Signals

Expected build signals are `buddy.o` appearing when `CONFIG_GPU_BUDDY=y` and KUnit test objects appearing when `CONFIG_GPU_BUDDY_KUNIT_TEST` is enabled. A DRM build with `CONFIG_DRM_BUDDY` should select this symbol transitively.
