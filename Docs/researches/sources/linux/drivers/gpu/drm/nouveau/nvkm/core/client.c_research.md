# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/core/client.c

## Purpose
Implements server-side NVKM client objects and child-class exposure for client and device creation.

## Important APIs/data structures
Exports `nvkm_client_new()`. Defines user client class `nvkm_uclient_sclass`, object function table `nvkm_client`, and child dispatch exposing `NVIF_CLASS_CLIENT` and device class creation.

## Control flow
User client construction unpacks `nvif_client_v0`, creates a new `nvkm_client`, then assigns object handles/debug inherited from the parent. `nvkm_client_new()` allocates and initializes root object, name, device handle, debug level, object RB tree, event callback, user memory list, and locks.

## Dependencies
Depends on NVIF client/device class definitions, unpack helpers, options/debug parsing, and `nvkm_udevice_sclass` from device code outside this subset.

## Integration points
Root of server-side object trees reached by `nvkm_ioctl()`. Client event callback is used by uevent delivery.

## Risks
Object handle/RB-tree initialization is security-sensitive because all later ioctls resolve through it. Name copy and debug inheritance must not expose uninitialized fields.

## Test/build signals
Runtime tests include client creation/destruction, nested clients, object lookup under concurrent ioctls, and event callback delivery.
