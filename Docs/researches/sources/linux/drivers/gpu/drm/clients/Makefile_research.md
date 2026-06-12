# Research: sources/linux/drivers/gpu/drm/clients/Makefile

## Purpose

This Makefile builds the DRM in-kernel client library and conditionally includes the fbdev and boot-log client implementations according to Kconfig.

## Important APIs/Data Structures

The important build variables are `subdir-ccflags-y`, `drm_client_lib-y`, `drm_client_lib-$(CONFIG_DRM_CLIENT_LOG)`, `drm_client_lib-$(CONFIG_DRM_FBDEV_EMULATION)`, and `obj-$(CONFIG_DRM_CLIENT_LIB)`.

`drm_client_setup.o` is always part of the client library. `drm_log.o` and `drm_fbdev_client.o` are optional members.

## Control Flow

Kbuild first adds `-I$(src)/..` so these files can include nearby DRM internal headers. If `CONFIG_DRM_CLIENT_LIB` is enabled, it links `drm_client_lib.o` from the fixed and conditional object list.

## Dependencies

The Makefile depends on Kconfig symbols defined in `clients/Kconfig`. Its source files depend on DRM core, DRM client helpers, fb helper code, draw helpers, and font support depending on selected objects.

## Integration Points

This is the build bridge between `CONFIG_DRM_CLIENT_LIB` and the implementation files `drm_client_setup.c`, `drm_fbdev_client.c`, and `drm_log.c`. It also exposes client code to include paths one level up in the DRM tree.

## Risks

Missing a conditional object causes configured runtime names to fail at link or silently lack functionality. Adding objects without matching Kconfig guards can build code that depends on unavailable helpers.

## Test/Build Signals

The primary signal is successful kernel or module linkage for `drm_client_lib.o` across combinations of `CONFIG_DRM_FBDEV_EMULATION` and `CONFIG_DRM_CLIENT_LOG`. Compile commands should show the parent DRM include directory in the client build.
