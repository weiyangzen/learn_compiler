# Research: sources/linux/drivers/gpu/drm/panthor/panthor_heap.h

## Purpose
Declares the Panthor tiler heap pool and heap-context management interface.

## Important APIs and Data Structures
Forward-declares `struct panthor_heap_pool`, `struct panthor_device`, and `struct panthor_vm`. Exposes heap create/destroy, pool create/destroy/refcount helpers, pool size query, heap grow, and return chunk operations. Output parameters return GPU VAs for heap context, first chunk, and newly grown chunks.

## Control Flow
There is no executable flow. Expected use is create a pool per VM, create/destroy heap contexts from user ioctls, grow/return chunks from scheduler or firmware event handling, query size for accounting, and destroy the pool when the VM/file is torn down.

## Dependencies
Depends only on Linux integer types and implementation in `panthor_heap.c`. Consumers must hold or obtain appropriate pool references when asynchronous grow/return work can outlive the caller.

## Integration Points
Used by `panthor_drv.c` heap ioctls and by VM/scheduler code that owns heap pools or services firmware tiler heap events.

## Risks
The API exposes raw GPU VAs and handles, so callers must pair them with the correct VM/pool. Grow can return `-ENOMEM` for policy limits as well as allocation failure, so callers should treat it as a signal to let firmware/userspace recover rather than only as system OOM.

## Test and Build Signals
Build validates prototypes across driver and scheduler users. Runtime validation is through tiler heap ioctls, grow/return paths, and memory accounting.
