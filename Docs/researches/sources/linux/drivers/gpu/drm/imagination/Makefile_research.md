# Research: sources/linux/drivers/gpu/drm/imagination/Makefile

## Purpose
This Makefile lists the object files that form the PowerVR DRM driver module and optional debug/test objects.

## Important APIs/data structures
`powervr-y` includes core driver objects for CCBs, contexts, device setup, firmware, GEM, HWRT, jobs, MMU, power, queues, streams, sync, and VM support. `powervr-$(CONFIG_DEBUG_FS)` adds `pvr_debugfs.o`. `obj-$(CONFIG_DRM_POWERVR)` builds `powervr.o`, and `obj-$(CONFIG_DRM_POWERVR_KUNIT_TEST)` builds `pvr_test.o`.

## Control flow
Kbuild composes the module based on selected config symbols. Object ordering is fixed by this list for compilation and linking.

## Dependencies
It depends on Kconfig symbols and the presence of the listed source files in the same directory.

## Integration points
This file connects the PowerVR source tree to the kernel DRM build.

## Risks
Omitting an object here can produce unresolved symbols or missing functionality. Adding debugfs under the wrong condition would break non-debugfs builds.

## Test/build signals
Successful module/built-in linkage under `CONFIG_DRM_POWERVR` and optional `CONFIG_DEBUG_FS`/KUnit configurations is the main signal.
