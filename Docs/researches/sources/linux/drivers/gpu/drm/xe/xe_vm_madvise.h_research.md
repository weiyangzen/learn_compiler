# Research: sources/linux/drivers/gpu/drm/xe/xe_vm_madvise.h

## Purpose
`xe_vm_madvise.h` exposes the MADVISE ioctl handler for Xe VM memory attribute advice.

## Important APIs/data structures
- Declares `xe_vm_madvise_ioctl(struct drm_device *dev, void *data, struct drm_file *file)`.
- Forward declares `struct drm_device`, `struct drm_file`, and `struct xe_bo`; `xe_bo` is not used by the prototype in this header.

## Control flow
- No control flow is implemented here. The declared ioctl is implemented in `xe_vm_madvise.c` and called from DRM ioctl dispatch.

## Dependencies
- Depends only on forward declarations, keeping include cost low.
- Consumers must include concrete DRM/Xe definitions before dereferencing the forwarded types.

## Integration points
- Included by VM ioctl registration or dispatcher code and by `xe_vm.c`, which includes this header among VM-related subsystem headers.

## Risks
- Minimal risk; the main maintenance issue is keeping the prototype synchronized with the ioctl implementation and dispatch table.

## Test/build signals
- Header guard `_XE_VM_MADVISE_H_` prevents duplicate inclusion.
- Build breaks quickly if the ioctl signature diverges from callers or implementation.
