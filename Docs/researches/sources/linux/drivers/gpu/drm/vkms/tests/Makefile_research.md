# Research: sources/linux/drivers/gpu/drm/vkms/tests/Makefile

## Purpose
Defines the VKMS KUnit test aggregate object and the individual test object files it contains.

## Important APIs/Data Structures
`vkms-kunit-tests-y` lists `vkms_config_test.o`, `vkms_format_test.o`, and `vkms_color_test.o`. `obj-$(CONFIG_DRM_VKMS_KUNIT_TEST)` links those into `vkms-kunit-tests.o`.

## Control Flow
The parent VKMS Makefile enters this directory when `CONFIG_DRM_VKMS_KUNIT_TEST` is enabled. Kbuild compiles each listed test source and links them into one test module/object.

## Dependencies
Depends on the `DRM_VKMS_KUNIT_TEST` Kconfig symbol, KUnit headers, and implementation symbols exported for KUnit by the VKMS sources.

## Integration Points
Connects the three listed KUnit source files to the kernel build. Those test files import the `EXPORTED_FOR_KUNIT_TESTING` namespace to reach helper APIs in the composer, format, and config code.

## Risks
Adding a new test file without updating this Makefile means the suite will not run. Removing or renaming a test source without updating it breaks test builds. The aggregate object assumes all tests can coexist in one module namespace.

## Test/Build Signals
No build was run. Expected signal is a `vkms-kunit-tests.o` target containing the `vkms-config`, `vkms-format`, and `vkms-color` suites when KUnit tests are enabled.
