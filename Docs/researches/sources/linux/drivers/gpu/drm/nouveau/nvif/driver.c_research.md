# Research: sources/linux/drivers/gpu/drm/nouveau/nvif/driver.c

## Purpose
Provides the small NVIF driver bootstrap wrapper for constructing a root client against an `nvif_driver`.

## Important APIs/data structures
The file operates on `struct nvif_driver`, `struct nvif_client`, and root `nvif_object` fields. Its entry point initializes client driver linkage before higher-level client construction.

## Control flow
The constructor path wires the client to the provided driver and prepares the root object so subsequent `nvif_client_ctor()` or object constructors can send ioctls through the selected backend.

## Dependencies
Depends on NVIF driver and client headers. Runtime behavior depends entirely on the backend driver's `ioctl`, `map`, `unmap`, `suspend`, and `resume` callbacks.

## Integration points
Used at Nouveau DRM client setup as the bridge between client-side NVIF wrappers and the server-side NVKM ioctl implementation.

## Risks
Because this layer is thin, incorrect driver pointer initialization propagates to every NVIF object call. There is little local validation beyond type-level compile checks.

## Test/build signals
Build catches signature drift in NVIF driver/client headers. Runtime signals are successful root client creation and first device object ioctl.
