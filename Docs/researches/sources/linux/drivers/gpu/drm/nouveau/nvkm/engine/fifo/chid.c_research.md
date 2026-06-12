# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/chid.c

## Purpose
This file implements FIFO channel/group ID allocation and associated event storage. It manages a bitmap of available IDs and an indexed data pointer array.

## Important APIs and Data Structures
Exports are `nvkm_chid_new()`, `nvkm_chid_ref()`, `nvkm_chid_unref()`, `nvkm_chid_get()`, and `nvkm_chid_put()`. The key structure is `nvkm_chid`.

## Control Flow
Creation allocates a flexible bitmap and a data pointer array, initializes refcount and lock, reserves IDs outside `[first, first + count)`, and initializes an event object. Get finds the first zero bit, marks it used, and stores caller data. Put clears the data pointer under the caller-provided data lock, clears the used bit, and unlocks.

## Dependencies
The file depends on `chid.h`, core event initialization/finalization, kernel bit operations, spinlocks, and refcounts.

## Integration Points
FIFO core uses CHID allocators for global channel IDs and sometimes CGIDs. Channel and group teardown call `nvkm_chid_put()` to release IDs. Event notifications for channel errors use the embedded event object.

## Risks
The allocator always chooses the first free ID, which is simple but can expose reuse assumptions. `nvkm_chid_put()` takes both allocator lock and caller data lock; incorrect lock pairing can deadlock. Reserved ranges must be correct per generation.

## Test and Build Signals
Runtime signals include ID allocation exhaustion returning `-1`, correct reservation behavior, event initialization success, and no stale `data[id]` after put.
