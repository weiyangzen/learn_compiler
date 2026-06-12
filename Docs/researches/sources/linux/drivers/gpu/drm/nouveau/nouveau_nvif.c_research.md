# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_nvif.c

## Purpose
`nouveau_nvif.c` implements the NVIF driver shim that lets Nouveau's DRM side talk directly to linked NVKM objects.

## Important APIs/Data Structures
The exported object is `const struct nvif_driver nvif_driver_nvkm`. Callback implementations map/unmap BAR handles with `ioremap`/`iounmap`, forward ioctls to `nvkm_ioctl()`, suspend/resume the NVKM client object, translate NVIF event callbacks to NVKM keep/drop values, and initialize NVKM clients with `nvkm_client_new()`.

## Control Flow
NVIF calls `.init` to create an NVKM client, `.ioctl` for object methods, `.map`/`.unmap` for MMIO mappings, and suspend/resume callbacks during PM. Events arrive through `nvkm_client_event()`, which recovers the `nvif_event` from the token object and calls its handler.

## Dependencies
It depends on NVKM core client/ioctl/object APIs, NVIF driver/client/event/ioctl definitions, and Linux I/O remapping.

## Integration Points
This shim is the transport layer for all NVIF calls issued by the listed Nouveau files, including memory constructors, VMM methods, events, channels, and device objects.

## Risks
The event token casts through integer/object pointers, so it depends on stable NVIF object ownership. The map helper directly maps supplied handles; incorrect handle/size data can expose invalid MMIO ranges. Suspend/resume must match NVKM object lifecycle state.

## Test/Build Signals
Build signals are linkage of `nvif_driver_nvkm`. Runtime signals include successful NVIF client creation, working object ioctls/events, and PM suspend/resume without NVKM object init/fini failures.
