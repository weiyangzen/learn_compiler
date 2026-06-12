# Research: sources/linux/fs/xfs/scrub/reap.h

## Purpose
This header declares block-reaping helpers used by online repair to dispose of old metadata extents and inode fork mappings.

## Important APIs/Data Structures
It declares reaping APIs for AG block bitmaps, filesystem block bitmaps, inode forks, metadata-directory filesystem blocks, and realtime block bitmaps when realtime support is enabled. `struct xrep_bufscan` describes buffer-cache scan state: starting disk address, maximum sectors, step size, and internal sector counter.

## Control Flow
There is no implementation flow in the header. Conditional compilation maps realtime reaping to `-EOPNOTSUPP` when `CONFIG_XFS_RT` is disabled. Buffer scan helpers are implemented in `reap.c`.

## Dependencies
The declarations depend on XFS scrub context, bitmap types, owner info, AG reservation types, inode/fork identifiers, realtime bitmap types, and disk address typedefs.

## Integration Points
Online repair modules include this header when they need to free or unmap stale metadata blocks after committing replacements. Buffer scan helpers are shared by reaping paths that must invalidate possible incore buffers.

## Risks
Callers must select the correct helper for AG metadata, file metadata, metadata-directory blocks, or realtime blocks because ownership and reservation semantics differ. Realtime behavior changes with build configuration.

## Test/Build Signals
Build coverage should include both realtime-enabled and realtime-disabled configurations. Runtime signals are negative errno values from reaping helpers and buffer scan exhaustion returning `NULL`.
