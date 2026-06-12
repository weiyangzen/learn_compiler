# Research: sources/linux/drivers/gpu/drm/xe/tests/Makefile

## Purpose
This Makefile wires Xe KUnit test objects into the kernel build when `CONFIG_DRM_XE_KUNIT_TEST` is enabled.

## Important APIs/Data Structures
It defines two composite objects: `xe_live_test.o`, built from `xe_live_test_mod.o`, and `xe_test.o`, built from `xe_test_mod.o`, `xe_args_test.o`, `xe_pci_test.o`, `xe_rtp_test.o`, and `xe_wa_test.o`.

## Control Flow
Kbuild conditionally adds the objects through `obj-$(CONFIG_DRM_XE_KUNIT_TEST)`. Live tests and normal tests are separated into different modules/objects.

## Dependencies
It depends on the kernel Kbuild system and the `CONFIG_DRM_XE_KUNIT_TEST` symbol.

## Integration Points
The file is the build entry point for the tests in this directory that are directly listed. Other live test suites are pulled in via exported suite declarations in `xe_live_test_mod.c`.

## Risks
Adding a test source without updating this Makefile or the suite module can leave it unbuilt. Live tests may require hardware and are intentionally separated from normal fake-device tests.

## Test/Build Signals
The main signal is successful kernel/KUnit build with `CONFIG_DRM_XE_KUNIT_TEST=y` or module-enabled configuration and visibility of the named KUnit suites at runtime.
