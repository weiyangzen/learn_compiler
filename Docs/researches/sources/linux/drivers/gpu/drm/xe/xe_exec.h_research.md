# Research: sources/linux/drivers/gpu/drm/xe/xe_exec.h

## Purpose
`xe_exec.h` declares the Xe exec submission IOCTL handler.

## Important APIs/data structures
The single API is `int xe_exec_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`. It forward-declares DRM device and file types.

## Control flow
There is no runtime control flow in the header. It provides the signature used by the DRM IOCTL table and implemented by `xe_exec.c`.

## Dependencies
The header avoids implementation dependencies by forward-declaring DRM types. Callers must include richer DRM/Xe headers only when they need struct definitions.

## Integration points
The DRM IOCTL dispatch table wires user `DRM_IOCTL_XE_EXEC`-style submission to `xe_exec_ioctl()`.

## Risks
The header does not expose helper APIs; all validation, locking, and scheduling behavior is hidden behind one IOCTL callback. Signature drift would break driver ops registration.

## Test/build signals
Build coverage is a matching implementation in `xe_exec.c` and successful IOCTL table compilation. Runtime coverage is exec submission behavior.
