# Research: sources/linux/drivers/dma-buf/sw_sync.c

## Purpose
`sw_sync.c` implements a software-backed DMA fence timeline for validation and testing. Instead of relying on hardware completion, it exposes a debugfs file that lets userspace create timelines, create fences on those timelines, increment timeline values, and inspect fence deadline hints.

## Important APIs/Data Structures
- `struct sync_timeline`: owns the fence context, current timeline value, RB tree, and ordered list of active points.
- `struct sync_pt`: embeds `struct dma_fence`, list/RB links, and an optional deadline.
- `sync_timeline_create()`, `sync_timeline_signal()`, `sync_pt_create()`: core lifecycle and signaling helpers.
- `sw_sync_ioctl_create_fence()`, `sw_sync_ioctl_inc()`, `sw_sync_ioctl_get_deadline()`: userspace control surface.
- `timeline_fence_ops`: binds fence callbacks for naming, signaling, release, and deadline propagation.

## Control Flow
- Opening `sw_sync` in debugfs creates a fresh `sync_timeline` named after the current task.
- `SW_SYNC_IOC_CREATE_FENCE` creates or reuses a point at the requested sequence number, wraps it in a `sync_file`, and installs a new FD.
- `SW_SYNC_IOC_INC` advances the timeline value, walks the ordered point list, signals all points whose `seqno` is now satisfied, and removes them from RB/list tracking.
- Release marks all still-pending fences with `-ENOENT`, signals them, and drops the timeline reference.
- `SW_SYNC_GET_DEADLINE` resolves a sync file FD back to a software sync fence and reports the earliest deadline if one was set through generic fence APIs.

## Dependencies
- Kernel fence framework: `dma_fence`, `dma_fence_ops`, `dma_fence_signal_locked()`.
- Sync-file infrastructure from `linux/sync_file.h`.
- Local debug/trace support from `sync_debug.h` and `sync_trace.h`.
- Debugfs file operations exported as `sw_sync_debugfs_fops`.

## Integration Points
- `sync_debug.c` publishes the `sw_sync` debugfs node and global timeline inspection.
- `sync_file.c` wraps created fences into shareable sync-file FDs.
- Generic fence users can call `dma_fence_set_deadline()` and this backend stores the earliest hint in `struct sync_pt`.

## Risks
- The file explicitly warns that misuse can deadlock kernel drivers from userspace.
- `SW_SYNC_IOC_CREATE_FENCE` taints the kernel because software fences are inherently unsafe for production synchronization.
- Timeline value updates and fence insertion/removal depend on correct lock ordering around `obj->lock`.
- Reuse of equal-seqno points is subtle and depends on successful RCU reference acquisition.

## Test/Build Signals
- No standalone tests are defined here; behavior is exposed through debugfs IOCTLs.
- Runtime signals include `trace_sync_timeline()` and debugfs visibility through `drivers/dma-buf/sync_debug.c`.
- Successful build requires the dma-fence and sync-file infrastructure already present in the dma-buf subsystem.
