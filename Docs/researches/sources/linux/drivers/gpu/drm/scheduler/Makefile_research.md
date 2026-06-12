# Research: sources/linux/drivers/gpu/drm/scheduler/Makefile

## Purpose

This Makefile declares how the DRM GPU scheduler objects are built in the kernel tree. It groups the scheduler core implementation into the `gpu-sched` composite object and conditionally includes KUnit scheduler tests.

## Important APIs/Data Structures

- `gpu-sched-y := sched_main.o sched_fence.o sched_entity.o` defines the object list that forms the scheduler module/built-in unit.
- `obj-$(CONFIG_DRM_SCHED) += gpu-sched.o` builds the scheduler core when DRM scheduler support is enabled.
- `obj-$(CONFIG_DRM_SCHED_KUNIT_TEST) += tests/` descends into the scheduler test directory when its KUnit option is selected.

## Control Flow

The file is evaluated by Kbuild. Enabling `CONFIG_DRM_SCHED` causes Kbuild to compile and link `sched_main.o`, `sched_fence.o`, and `sched_entity.o` into `gpu-sched.o`. Enabling `CONFIG_DRM_SCHED_KUNIT_TEST` additionally recurses into `drivers/gpu/drm/scheduler/tests`.

## Dependencies

The Makefile depends on Kbuild variables and configuration symbols. The object list assumes the scheduler implementation remains split across `sched_main.c`, `sched_fence.c`, and `sched_entity.c`; moving core logic into new files requires updating this list.

## Integration Points

This file is the build-system integration point between Kconfig selections and the DRM scheduler source files. It also connects test builds to the `tests/Makefile` in the subdirectory.

## Risks

Forgetting to add a new scheduler source file to `gpu-sched-y` would produce unresolved symbols or missing behavior. Removing an object from the list can silently drop exported APIs from builds. The KUnit recursion is gated independently, so tests may not build even when the scheduler core does.

## Test/Build Signals

The main signal is a successful kernel or module build with `CONFIG_DRM_SCHED=y/m`. Test coverage is signaled by successful KUnit build and execution when `CONFIG_DRM_SCHED_KUNIT_TEST` is enabled.
