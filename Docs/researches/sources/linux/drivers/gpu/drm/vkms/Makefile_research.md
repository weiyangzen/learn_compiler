# Research: sources/linux/drivers/gpu/drm/vkms/Makefile

## Purpose
Defines the object composition for the VKMS driver module and conditionally descends into the KUnit test directory.

## Important APIs/Data Structures
The `vkms-y` aggregate lists driver objects: `vkms_drv.o`, plane/output/format/CRTC/composer/writeback/connector/config/configfs/colorop/LUT objects. `obj-$(CONFIG_DRM_VKMS)` links `vkms.o`, and `obj-$(CONFIG_DRM_VKMS_KUNIT_TEST)` includes `tests/`.

## Control Flow
When `CONFIG_DRM_VKMS` is enabled, Kbuild links every listed `vkms-y` object into the `vkms` built-in object or module. When `CONFIG_DRM_VKMS_KUNIT_TEST` is enabled, Kbuild also processes `sources/linux/drivers/gpu/drm/vkms/tests/Makefile`.

## Dependencies
Depends on the Kconfig symbols defined in `Kconfig` and on every listed object having matching source in the VKMS directory. It also relies on Kbuild's aggregate object convention.

## Integration Points
This file ties together the public prototypes declared in `vkms_drv.h`, `vkms_config.h`, `vkms_connector.h`, `vkms_formats.h`, and `vkms_composer.h` with implementation objects. It is also the build bridge from the driver to the KUnit test suite.

## Risks
Any source added to the VKMS subsystem must be listed here or included through another object, otherwise code may compile in isolation but not link into the driver. Conversely, stale object names break the VKMS build. Enabling tests depends on both this file and the nested test Makefile.

## Test/Build Signals
No build was run. Expected build signals are successful `vkms.o` linkage when `CONFIG_DRM_VKMS` is enabled and test directory traversal when `CONFIG_DRM_VKMS_KUNIT_TEST` is enabled.
