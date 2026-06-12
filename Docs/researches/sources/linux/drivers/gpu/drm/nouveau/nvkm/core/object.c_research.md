# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/object.c

## Purpose
Implements generic NVKM object lookup, insertion/removal, lifecycle, callback dispatch, and construction.

## Important APIs/data structures
Exports `nvkm_object_search()`, `nvkm_object_insert()`, `nvkm_object_remove()`, callback wrappers for mthd/ntfy/map/unmap/bind, `nvkm_object_init()`, `nvkm_object_fini()`, `nvkm_object_dtor()`, `nvkm_object_del()`, `nvkm_object_ctor()`, and object allocation helpers. Uses parent child lists, client RB tree, object function table, and optional engine refs.

## Control flow
Objects are constructed with class/client/handle metadata and optional engine refs. Init runs object init then child init; failure unwinds children and fini. Fini walks children in reverse, then object fini, with suspend-specific recovery. Destruction deletes children, unmaps, calls dtor, unrefs engine, removes object from registries, and frees.

## Dependencies
Depends on NVKM client object registry, engine ref/unref, event/notification callbacks, and debug timing/logging.

## Integration points
Foundation for all server-side NVIF objects reached through ioctl dispatch.

## Risks
Lifecycle ordering is complex, especially suspend failure recovery and child traversal. RB-tree lookup is protected by `obj_lock`, but object lifetime must still be coordinated by callers.

## Test/build signals
Test nested object creation, init/fini failure unwinds, suspend/resume recovery, object lookup by handle, duplicate insertion, map/unmap delegation, and deletion ordering.
