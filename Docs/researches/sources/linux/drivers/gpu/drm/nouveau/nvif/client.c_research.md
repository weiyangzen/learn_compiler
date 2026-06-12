# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/client.c

## Purpose
Implements NVIF client construction, destruction, suspend, and resume wrappers.

## Important APIs/data structures
Exports `nvif_client_ctor()`, `nvif_client_dtor()`, `nvif_client_suspend()`, and `nvif_client_resume()`. Operates on `struct nvif_client`, its root `nvif_object`, and the associated `nvif_driver`.

## Control flow
Constructor creates an `NVIF_CLASS_CLIENT` child object under a parent client unless constructing the root, then points the object back to the client, assigns a root handle, and inherits the driver. Suspend/resume forward directly to driver callbacks. Destructor destroys the root object and clears the driver pointer.

## Dependencies
Depends on NVIF object creation, ioctl class definitions, and driver callback implementations.

## Integration points
Root of most client-side NVIF object trees; device, MMU, display, event, and memory objects are constructed beneath it.

## Risks
Parent/root distinction is subtle: root construction passes NULL parent through `nvif_object_ctor()`. Clearing `driver` after dtor prevents stale calls but callers must stop using the client afterward.

## Test/build signals
Build checks NVIF class definitions. Runtime tests include client open/close, nested client creation, and suspend/resume propagation.
