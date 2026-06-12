# Research: sources/linux/drivers/gpu/drm/qxl/Makefile

## Purpose
This Makefile defines the object composition for the QXL DRM driver.

## Important APIs/data structures
- `qxl-y` lists all translation units linked into the composite `qxl.o`.
- `obj-$(CONFIG_DRM_QXL) += qxl.o` connects the object to the Kconfig option.

## Control flow
Build control is direct: if `CONFIG_DRM_QXL` is enabled, kbuild links the listed object files into `qxl.o`. The order groups driver, KMS, display, memory management, object, command, image, draw, debugfs, IRQ, dumb buffer, ioctl, release, and PRIME support.

## Dependencies
The listed objects depend on the QXL headers in this directory and kernel DRM, PCI, TTM, debugfs, and helper facilities selected by Kconfig.

## Integration points
The Makefile is the build integration point for all QXL source files in this work item. Adding a new C file for QXL functionality would require adding its object to `qxl-y`.

## Risks
Missing an object from `qxl-y` would surface as unresolved symbols or absent functionality. The Makefile assumes every listed object builds under the same `CONFIG_DRM_QXL` condition, so per-feature conditional compilation must happen inside source files or Kconfig selections.

## Test/build signals
A successful `qxl.o` link verifies that the listed objects provide all referenced symbols, including lifecycle functions, GEM object callbacks, KMS setup, ioctls, and PRIME hooks.
