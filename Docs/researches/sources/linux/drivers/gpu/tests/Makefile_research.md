# Research: sources/linux/drivers/gpu/tests/Makefile

## Purpose

This Makefile builds the GPU buddy KUnit test module from its test source and shared random helper.

## Important APIs/Data Structures

- `gpu_buddy_tests-y` lists `gpu_buddy_test.o` and `gpu_random.o` as objects linked into the test module.
- `obj-$(CONFIG_GPU_BUDDY_KUNIT_TEST)` includes `gpu_buddy_tests.o` when the Kconfig symbol is enabled.

## Control Flow

- Kbuild evaluates the config symbol.
- If enabled, it compiles the two objects and links them into the `gpu_buddy_tests` module/object.

## Dependencies

- The `CONFIG_GPU_BUDDY_KUNIT_TEST` Kconfig option must exist elsewhere.
- `gpu_buddy_test.c` depends on the GPU buddy allocator and KUnit.
- `gpu_random.c` provides helper symbols used by the test.

## Integration Points

- Kernel test builds use this file to include GPU buddy allocator tests.
- The resulting test suite is registered by `kunit_test_suite()` in `gpu_buddy_test.c`.

## Risks

- If helper objects are omitted, random-order functions fail to link.
- The file does not declare dependencies itself; incorrect Kconfig selection can hide or expose the test unexpectedly.

## Test/Build Signals

- `CONFIG_GPU_BUDDY_KUNIT_TEST=y/m` should build `gpu_buddy_tests.o`.
- Link failures around `gpu_random_*` indicate object-list drift.
- Running KUnit should show a suite named `gpu_buddy`.
