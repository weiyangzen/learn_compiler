# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/ramht.c

## Purpose
Implements RAMHT hash-table management for older FIFO object handle lookup.

## Important APIs/data structures
Exports `nvkm_ramht_new()`, `nvkm_ramht_del()`, `nvkm_ramht_insert()`, `nvkm_ramht_remove()`, and `nvkm_ramht_search()`. Uses `struct nvkm_ramht`, backing `nvkm_gpuobj`, parent GPU object, and per-slot `nvkm_ramht_data`.

## Control flow
Hash folds handle bits and channel ID into a slot. Search and insert linearly probe until match/free/full. Insert binds an object into the RAMHT context when supported, writes handle/context words into the GPU object, and returns a cookie. Remove rewrites the slot as empty.

## Dependencies
Depends on GPU object allocation/binding/accessors, engine object binding, device card type, and hash-table size as a power-of-two-style order.

## Integration points
Used by legacy FIFO/channel code to expose object handles to hardware.

## Risks
Linear probing can fill and return `-ENOSPC`. Context bit shifting depends on generation-specific address conventions. Duplicate handles return `-EEXIST`.

## Test/build signals
Tests should insert/search/remove across collisions, bind failure paths, pre/post NV50 instance address selection, and full-table behavior.
