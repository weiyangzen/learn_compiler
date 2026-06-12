# Research: sources/linux/drivers/gpu/drm/xe/xe_query.h

## Purpose
Declares the Xe device query ioctl entry point.

## Important APIs/Data Structures
- `xe_query_ioctl(struct drm_device *dev, void *data, struct drm_file *file)` is the single exported query handler.

## Control Flow
The header contains no implementation; DRM ioctl registration calls into the implementation in `xe_query.c`.

## Dependencies
Forward-declares `drm_device` and `drm_file`.

## Integration Points
Used by the driver ioctl table or dispatch layer to expose device queries to userspace.

## Risks
Any signature mismatch with the DRM ioctl table would break query dispatch at build time.

## Test/Build Signals
Compiler checks the declaration against the implementation and ioctl users.
