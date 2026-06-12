# Research: sources/linux/arch/powerpc/platforms/cell/spufs/gang.c

## Purpose
- Manages `spufs` gangs, which group multiple contexts and carry affinity metadata shared across them.
- Provides simple refcounted lifecycle and list membership operations for gang objects.

## Important APIs/Data Structures
- `struct spu_gang`: contains context list, affinity list head, mutexes, reference count, and liveness counters.
- `alloc_spu_gang()`, `get_spu_gang()`, `put_spu_gang()`.
- `spu_gang_add_ctx()` and `spu_gang_remove_ctx()`.

## Control Flow
- `alloc_spu_gang()` allocates zeroed storage, initializes locks/lists/refcount, and starts `alive = 1`.
- `spu_gang_add_ctx()` takes the gang mutex, stores a referenced gang pointer in the context, links it into `gang->list`, and increments `contexts`.
- `spu_gang_remove_ctx()` removes affinity links if present, clears the context from the gang list, decrements the context count, then drops the gang reference.
- `destroy_spu_gang()` warns if contexts or list links remain at final release.

## Dependencies
- Depends only on `spufs.h` shared definitions and generic list/kref/slab helpers.

## Integration Points
- `inode.c` creates gang directories and stores `struct spu_gang *` in `spufs_inode_info`.
- `context.c` attaches/detaches contexts to gangs during allocation and destruction.
- `sched.c` reads gang affinity fields to place related contexts on coordinated SPUs.

## Risks
- Affinity bookkeeping is partially cleared here and partially maintained in `inode.c`/`sched.c`; inconsistencies can leave stale offsets or list topology.
- `alive` is a separate concept from `contexts`, so gang teardown depends on VFS lifecycle as well as reference counts.

## Test/Build Signals
- Built into `spufs.o`.
- Gang behavior is visible through `spu_create(..., SPU_CREATE_GANG, ...)` flows handled in `inode.c` and through affinity scheduling decisions in `sched.c`.
