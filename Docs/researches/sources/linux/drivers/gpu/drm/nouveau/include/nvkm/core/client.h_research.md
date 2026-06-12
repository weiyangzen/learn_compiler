# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/core/client.h

## Purpose
Declares the internal NVKM client object, object tree bookkeeping, client naming/device association, user-memory tracking, event callback storage, and NVIF logging macros used by server-side ioctl handling.

## Important APIs/Data Structures
- Structs: `nvkm_client`, `nvkm_object`, `rb_root`, `list_head`.
- Macros: `nvkm_client`, `nvif_printk`, `nvif_fatal`, `nvif_error`, `nvif_debug`, `nvif_trace`, `nvif_info`, and `nvif_ioctl`.
- Functions/prototypes: `nvkm_client_new`.
- Important fields: `name`, `device`, `debug`, `objroot`, `obj_lock`, `event`, `umem`, and `lock` in `struct nvkm_client`.

## Control Flow
`nvkm_client_new()` creates the server-side client object and records the event callback used for user notifications. NVKM object handling then uses the client object tree and locks to track child objects, while logging macros format messages with client name, object handle, and class.

## Dependencies
- Direct includes: `core/object.h`.
- Depends on Linux rbtree/list/spinlock types made available through the NVKM core include stack and on debug-level constants used by the logging macros.

## Integration Points
- Integrated with server-side NVIF ioctl dispatch and object lifetime management.
- The `nvkm_client(p)` macro recovers the enclosing client from an embedded `nvkm_object`.
- Logging macros provide the client-facing diagnostic layer consumed by NVKM object implementations.

## Risks
The client owns object lookup state and user-memory bookkeeping, so locking and lifetime mistakes can leak objects, race ioctl teardown, or log through freed client state. Debug-level filtering also assumes the client pointer in each object is valid.

## Test/Build Signals
- Build signal: protected by an include guard.
- Build coverage must compile object implementations that embed or access `struct nvkm_client` and call `nvkm_client_new()`.
- Runtime validation comes from NVIF client creation, ioctl object operations, user event delivery, and teardown paths.
