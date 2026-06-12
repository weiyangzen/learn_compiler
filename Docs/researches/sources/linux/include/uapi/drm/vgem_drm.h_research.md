# Research: sources/linux/include/uapi/drm/vgem_drm.h

## Purpose
This header defines the small virtual GEM UAPI for attaching and signaling fences on VGEM buffer objects. It is primarily a synchronization/testing interface around GEM-like objects rather than a hardware command submission API.

## Important APIs/Data Structures
The ioctl set contains `DRM_IOCTL_VGEM_FENCE_ATTACH` and `DRM_IOCTL_VGEM_FENCE_SIGNAL`. `drm_vgem_fence_attach` takes a GEM handle and flags, supports `VGEM_FENCE_WRITE`, and returns an output fence descriptor/handle in `out_fence`. `drm_vgem_fence_signal` identifies a fence to signal and carries reserved flags.

## Control Flow
Userspace attaches a fence to a VGEM handle, optionally marking it as a write fence, receives the fence output, and later signals that fence through the signal ioctl. The interface allows tests and virtual workflows to model synchronization without submitting GPU work.

## Dependencies
The header includes `drm.h` and depends on DRM ioctl encoding, GEM handles, and core fence/sync-file semantics implemented outside this header. It uses fixed-width Linux UAPI integer fields and has backwards-compatibility comments for struct changes.

## Integration Points
VGEM integrates with DRM synchronization tests, dma-buf/fence workflows, and userspace components that need a virtual producer or consumer of fences. It is useful for validating cross-driver synchronization behavior without a physical GPU command queue.

## Risks
The ABI is small, but handle validity, fence lifetime, duplicate signaling, and write versus read semantics must be correct. Reserved flags and padding need validation so future extension space remains usable.

## Test/Build Signals
Signals include UAPI header compilation, ioctl-number stability, attach/signal tests, write-fence behavior, invalid-handle rejection, double-signal behavior, and cross-driver fence import/export tests.
