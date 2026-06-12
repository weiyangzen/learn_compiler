# Research: sources/linux/drivers/gpu/drm/i915/gvt/Makefile

## Purpose
This Makefile fragment defines which GVT source objects are linked into the `kvmgt` object when `CONFIG_DRM_I915_GVT` is enabled.

## Important APIs and Data Structures
There are no C APIs or data structures. The key build variable is `kvmgt-$(CONFIG_DRM_I915_GVT)`, which appends object files from the `gvt/` subtree including aperture/resource management, config space, command parser, debugfs, display, dmabuf, EDID, execlist, firmware, GTT, handlers, interrupt, KVMGT, MMIO, opregion, page tracking, scheduling, trace points, and vGPU management.

## Control Flow
Build control is conditional on the Kconfig symbol. If enabled, all listed object files become part of the GVT build; if disabled, this fragment contributes nothing to `kvmgt`.

## Dependencies
The fragment depends on kernel kbuild conventions and the relative object paths under `drivers/gpu/drm/i915/gvt`.

## Integration Points
It is the build integration point for all GVT components covered by this group. Adding or removing an object here determines whether its exported functions are available to the rest of the i915 GVT subsystem.

## Risks
Missing objects cause link failures for cross-file references or silently remove expected functionality if code is no longer referenced. Ordering is less important than completeness, but duplicate or stale object names would break the build.

## Test and Build Signals
The primary signal is a successful kernel build with `CONFIG_DRM_I915_GVT=y` or modular equivalent. Link errors identify missing object dependencies.
