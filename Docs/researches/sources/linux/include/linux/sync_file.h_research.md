# Research: sources/linux/include/linux/sync_file.h

## Purpose
This header defines the sync-file abstraction used to export DMA fences to userspace through file descriptors.

## Important APIs/Data Structures
The core structure is `struct sync_file`, containing the backing `struct file`, optional debugfs list node, waitqueue, flags, a `struct dma_fence *`, and a fence callback. APIs include `sync_file_create()`, `sync_file_get_fence()`, and `sync_file_get_name()`. The `POLL_ENABLED` flag records whether userspace polling is active.

## Control Flow
A driver creates a sync file from a DMA fence and passes the resulting file descriptor to userspace through subsystem-specific mechanisms. Userspace can poll the file; fence signaling uses the callback and waitqueue to wake pollers. Consumers can resolve a file descriptor back to a fence with `sync_file_get_fence()`.

## Dependencies
The header depends on kernel types, time, lists, spinlocks, DMA fences, and DMA fence arrays. It also references `struct file` and wait queues through included headers.

## Integration Points
It integrates graphics, DMA-BUF, media, and other fence-producing subsystems with userspace synchronization APIs.

## Risks
Fence lifetime and file lifetime must be paired correctly. Poll state is bit-based and must be updated consistently by implementation code. Debugfs list membership exists only under `CONFIG_DEBUG_FS`, so code must not assume it unconditionally.

## Test/Build Signals
Build signals include DMA fence and sync-file users compiling with and without debugfs. Runtime signals include poll waking on fence signal, successful fence retrieval from fd, correct merged-fence naming, and no fence reference leaks.
