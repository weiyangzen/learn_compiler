# Research: sources/linux/drivers/gpu/drm/vkms/Kconfig

## Purpose
Defines configuration switches for the Virtual Kernel Mode Setting driver and its KUnit tests. It exposes VKMS as an experimental DRM driver and gates unit tests behind both VKMS and KUnit.

## Important APIs/Data Structures
The relevant symbols are `DRM_VKMS` and `DRM_VKMS_KUNIT_TEST`. `DRM_VKMS` is a tristate depending on `DRM && MMU`, selecting DRM client selection, KMS helpers, GEM shmem helpers, CRC32, and configfs. `DRM_VKMS_KUNIT_TEST` is a tristate depending on `DRM_VKMS && KUNIT` and defaults to `KUNIT_ALL_TESTS`.

## Control Flow
Kconfig selection controls whether `vkms.o` and `tests/` are built by the Makefiles. Selecting VKMS as a module builds the driver as `vkms`. Enabling KUnit tests builds the dedicated test object only when VKMS and KUnit are enabled.

## Dependencies
Depends on DRM infrastructure, MMU support, KMS helper APIs, GEM shmem helper APIs, CRC32, configfs, and KUnit for the tests.

## Integration Points
The symbols are consumed by the VKMS Makefiles and by conditional KUnit exports in implementation headers/sources. `DRM_VKMS_KUNIT_TEST` is the build-time switch that makes the KUnit test sources participate in the kernel build.

## Risks
Because `DRM_VKMS` selects `CONFIGFS_FS`, VKMS brings configfs support into builds that enable it. KUnit tests are not intended for distributions or normal kernels, so enabling `KUNIT_ALL_TESTS` may pull them into broad test builds.

## Test/Build Signals
No local Kconfig resolution was run. Expected build signal is that `CONFIG_DRM_VKMS=m/y` builds the driver and `CONFIG_DRM_VKMS_KUNIT_TEST=m/y` builds `vkms-kunit-tests.o`.
