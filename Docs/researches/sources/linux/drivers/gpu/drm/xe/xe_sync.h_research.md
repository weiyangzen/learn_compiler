# Research: sources/linux/drivers/gpu/drm/xe/xe_sync.h

## Purpose
Declares sync parsing, waiting, signaling, cleanup, input-fence, and user-fence helper APIs.

## Important APIs/Data Structures
Defines parse flags `SYNC_PARSE_FLAG_EXEC`, `SYNC_PARSE_FLAG_LR_MODE`, and `SYNC_PARSE_FLAG_DISALLOW_USER_FENCE`, and exposes functions operating on `struct xe_sync_entry`.

## Control Flow
Callers parse each user sync entry with context flags, add dependencies to jobs, wait on input fences where required, signal output syncs with completion fences, and cleanup references.

## Dependencies
Depends on `xe_sync_types.h` and forward declarations for DRM syncobj, Xe device/file/queue/job/VM, and dma fences.

## Integration Points
Included by ioctl execution, VM bind, and scheduler paths that mediate userspace synchronization.

## Risks
Parse flags materially change accepted sync types; callers must pass the right mode to avoid allowing unsupported user fences or LR-mode signals.

## Test/Build Signals
Compile all sync users and test each flag combination against expected uAPI validation.
