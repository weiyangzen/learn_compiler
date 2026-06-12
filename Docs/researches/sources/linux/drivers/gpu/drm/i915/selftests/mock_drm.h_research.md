# Research: sources/linux/drivers/gpu/drm/i915/selftests/mock_drm.h

## Purpose
This header provides a tiny DRM file mock for i915 selftests. It lets tests obtain a fake `struct file` and recover the embedded `struct drm_file` without opening a real DRM node.

## Important APIs/data structures
`mock_file(struct drm_i915_private *i915)` calls `mock_drm_getfile()` on the i915 DRM device. `to_drm_file(struct file *f)` returns `f->private_data`. It forward-declares `drm_file` and `file`.

## Control flow
Selftests allocate a mock file for a device, pass it into APIs that require file context, then use normal file cleanup paths outside this header.

## Dependencies
The header includes `i915_drv.h` and `i915_utils.h`, and relies on the `mock_drm_getfile()` helper made available by the selftest environment.

## Integration points
It integrates GEM and DRM-file-facing selftests with APIs that are normally driven by userspace file descriptors.

## Risks
The helper assumes `file->private_data` is a `drm_file`. It is only safe for mock files produced by the matching mock DRM helper.

## Test/build signals
Compilation validates availability of `mock_drm_getfile()`. Runtime signal is successful setup and teardown of mock file-backed GEM paths.
