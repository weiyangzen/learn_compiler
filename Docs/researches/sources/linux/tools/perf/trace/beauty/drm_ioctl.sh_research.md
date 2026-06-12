# Research: sources/linux/tools/perf/trace/beauty/drm_ioctl.sh

## Purpose
This script generates a C lookup array for DRM ioctl command names so perf trace can print DRM ioctl numbers symbolically.

## Important APIs/data structures
The generated output conditionally emits `DRM_COMMAND_BASE` if needed and defines `static const char *drm_ioctl_cmds[]`. Generic DRM ioctls are indexed by their command number, while i915 private ioctls are indexed as `DRM_COMMAND_BASE + value`.

## Control flow
The script selects a DRM header directory from its optional argument or a default tools path. It prints a guard for `DRM_COMMAND_BASE`, extracts `DRM_IOCTL_*` macros using `DRM_IO*()` forms from `drm.h`, extracts `DRM_I915_*` numeric command definitions from `i915_drm.h`, transforms both with `sed`, and prints a closing array brace.

## Dependencies
It depends on shell tools `grep` and `sed`, plus `drm.h` and `i915_drm.h` in the selected header directory. The generated C depends on DRM ioctl macros being compatible with array indexing used by perf's ioctl beautifier.

## Integration points
The generated array is consumed by perf trace ioctl command formatting, enabling DRM and i915-specific ioctl display.

## Risks
The parsing is regex-based and can miss multiline definitions or macros with unexpected spacing. It covers i915 private commands but not necessarily every DRM driver private namespace. Stale copied DRM headers lead to stale trace output.

## Test/build signals
Successful generation produces valid C initializers. Runtime signal is `perf trace` printing DRM ioctl command names such as mode-setting or GEM commands instead of raw ioctl numbers.
