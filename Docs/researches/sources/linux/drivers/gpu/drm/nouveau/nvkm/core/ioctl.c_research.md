# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/ioctl.c

## Purpose
Implements server-side NVIF ioctl dispatch for object class queries, object creation/deletion, methods, mapping, and unmapping.

## Important APIs/data structures
Exports `nvkm_ioctl()`. Internal dispatch uses `nvkm_ioctl_v0[]`, `nvkm_ioctl_path()`, `nvkm_ioctl_sclass_*`, `nvkm_ioctl_new()`, `nvkm_ioctl_del()`, `nvkm_ioctl_mthd()`, `nvkm_ioctl_map()`, and `nvkm_ioctl_unmap()`. Operates on `nvkm_client` and `nvkm_object` trees.

## Control flow
Top-level ioctl unpacks `nvif_ioctl_v0`, resolves the target object by handle, validates the ioctl type, and calls the corresponding handler. NEW resolves a child class, constructs an object, assigns handles, initializes it, inserts it into the client's RB tree, and links it into the parent tree. DEL tears down by object handle. MTHD/MAP/UNMAP delegate to object callbacks.

## Dependencies
Depends on NVIF ioctl ABI, unpack helpers, NVKM object lifecycle, class discovery, RB-tree object registry, and client debug logging.

## Integration points
Primary bridge from client-side `nvif_object_ioctl()` into NVKM server objects.

## Risks
Handle/object insertion and removal are security-critical. Partial construction must unwind init/insert/link steps correctly. Unsupported RD/WR ioctls return `-ENOSYS`.

## Test/build signals
Tests should exercise class enumeration, object create/init failure unwind, duplicate handles, methods with flexible payloads, map/unmap, and delete of nested objects.
