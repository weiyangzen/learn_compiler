# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_abi16.h

## Purpose
This header declares the ABI16 compatibility state and ioctl entry points shared by the Nouveau DRM ioctl implementation. It defines per-client channel/notifier bookkeeping and legacy ioctl command numbers for older userspace.

## Important APIs/Data Structures
- Data structures: `drm_device`, `drm_file`, `nouveau_abi16_ntfy`, `nvif_object`, `list_head`, `nvkm_mm_node`, `nouveau_abi16_chan`, `nouveau_channel`, `nouveau_bo`, `nouveau_vma`, `nvkm_mm`, `nouveau_sched`, `nouveau_abi16`, `nouveau_cli`, `nouveau_drm`, `drm_nouveau_grobj_alloc`, `drm_nouveau_setparam`, `drm_nouveau_notifierobj_alloc`, `drm_nouveau_gpuobj_free`.
- Functions/prototypes: `nouveau_abi16_ioctl_getparam`, `nouveau_abi16_ioctl_get_zcull_info`, `nouveau_abi16_ioctl_channel_alloc`, `nouveau_abi16_ioctl_channel_free`, `nouveau_abi16_ioctl_grobj_alloc`, `nouveau_abi16_ioctl_notifierobj_alloc`, `nouveau_abi16_ioctl_gpuobj_free`, `nouveau_abi16_put`, `nouveau_abi16_fini`, `nouveau_abi16_swclass`, `nouveau_abi16_ioctl`.
- Macros/constants: `__NOUVEAU_ABI16_H__`, `ABI16_IOCTL_ARGS`, `NOUVEAU_GEM_DOMAIN_VRAM`, `NOUVEAU_GEM_DOMAIN_GART`, `DRM_IOCTL_NOUVEAU_SETPARAM`, `DRM_IOCTL_NOUVEAU_GROBJ_ALLOC`, `DRM_IOCTL_NOUVEAU_NOTIFIEROBJ_ALLOC`, `DRM_IOCTL_NOUVEAU_GPUOBJ_FREE`.

## Control Flow
The header has no executable flow; it defines the lock-protected state consumed by `nouveau_abi16.c`, including channel lists, notifier lists, GEM/VMA scheduler handles, and helper prototypes.

## Dependencies
- Includes: No direct `#include` directives; it relies on forward declarations and types supplied by includers..
- Type dependencies: NVKM base objects and device/subdevice ownership; Nouveau DRM client, connector, channel, and GEM state.

## Integration Points
Integrated by the matching Nouveau C implementation and by DRM call sites that need the declared helper functions or shared state.

## Risks
Risks are mostly interface drift between this header and its C implementation or callers.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Runtime validation comes indirectly through NVKM object/subdevice/device initialization and teardown paths.
