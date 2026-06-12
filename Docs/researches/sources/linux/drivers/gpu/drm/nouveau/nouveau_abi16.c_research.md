# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_abi16.c

## Purpose
This implementation preserves Nouveau's legacy ABI16/DRM_IOCTL_NOUVEAU_* compatibility layer on top of the newer NVIF, channel, GEM, VMM, and scheduler internals. It tracks per-client ABI16 channels, notifier objects, and a small surviving subset of NVIF object handles so older userspace can still allocate channels, graphics objects, notifier objects, query parameters, and issue compatibility NVIF ioctls.

## Important APIs/Data Structures
- Data structures: `nouveau_abi16`, `drm_file`, `nouveau_cli`, `nouveau_abi16_obj`, `nvif_object`, `list_head`, `nouveau_drm`, `nouveau_abi16_chan`, `nouveau_abi16_ntfy`, `nvif_device`, `nvif_mclass`, `nvkm_device`, `nvkm_gr`, `drm_nouveau_getparam`, `pci_dev`, `ttm_resource_manager`, `drm_nouveau_get_zcull_info`, `nvkm_gr_zcull_info`, `drm_nouveau_channel_alloc`, `drm_nouveau_channel_free`.
- Enums: `nouveau_abi16_obj_type`.
- Functions/prototypes: `nouveau_abi16`, `nouveau_abi16_get`, `nouveau_abi16_put`, `nouveau_abi16_obj_find`, `nouveau_abi16_obj_del`, `nouveau_abi16_obj_new`, `nouveau_abi16_swclass`, `nouveau_abi16_ntfy_fini`, `nouveau_abi16_chan_fini`, `nouveau_abi16_fini`, `getparam_dma_ib_max`, `nouveau_abi16_ioctl_getparam`, `nouveau_abi16_ioctl_get_zcull_info`, `nouveau_abi16_ioctl_channel_alloc`, `nouveau_abi16_chan`, `nouveau_abi16_ioctl_channel_free`, `nouveau_abi16_ioctl_grobj_alloc`, `nouveau_abi16_ioctl_notifierobj_alloc`, `nouveau_abi16_ioctl_gpuobj_free`, `nouveau_abi16_ioctl_mthd`, `nouveau_abi16_ioctl_del`, `nouveau_abi16_ioctl_new`, `nouveau_abi16_ioctl_sclass`, `nouveau_abi16_ioctl`.

## Control Flow
The main flow is ioctl dispatch. `nouveau_abi16_get()` lazily allocates per-client state under `nouveau_cli.mutex`, each public ioctl validates legacy user arguments, finds or creates `nouveau_abi16_chan` / `nouveau_abi16_obj` records, calls NVIF or Nouveau channel/GEM helpers, and returns through `nouveau_abi16_put()` to release the lock. Channel allocation disables uninitialized UVMM mixing, maps legacy engine selections to runlists, creates a Nouveau channel, optionally creates a scheduler for VM_BIND clients, allocates a GART notifier BO, maps it for Tesla+, exports a GEM handle, and initializes an `nvkm_mm` heap. Teardown idles channels, cancels scheduler entities, frees notifier heap nodes, destroys NVIF objects, drops VMA/pin/GEM references, and removes list entries.

## Dependencies
- Includes: `<nvif/client.h>`, `<nvif/driver.h>`, `<nvif/fifo.h>`, `<nvif/ioctl.h>`, `<nvif/class.h>`, `<nvif/cl0002.h>`, `<nvif/unpack.h>`, `"nouveau_drv.h"`, `"nouveau_dma.h"`, `"nouveau_exec.h"`, `"nouveau_gem.h"`, `"nouveau_chan.h"`, `"nouveau_abi16.h"`, `"nouveau_vmm.h"`, `"nouveau_sched.h"`.
- Type dependencies: NVKM base objects and device/subdevice ownership; Nouveau DRM client, connector, channel, and GEM state; Linux platform/PCI/ACPI device APIs.

## Integration Points
This file is reached from Nouveau DRM ioctl tables through the prototypes in `nouveau_abi16.h`. It bridges UAPI structs from `drm/nouveau_drm.h` to NVIF object constructors, `nouveau_channel_new()`, `nouveau_gem_new()`, `nouveau_vma_new()`, `nvkm_mm_*()`, `nouveau_sched_*()`, `nvkm_gr_units()`, and TTM resource usage. It also contains compatibility class translations for software, video, and copy-engine classes expected by old Mesa/DRI userspace.

## Risks
The highest risks are legacy compatibility regressions, lock lifetime mistakes around `nouveau_cli.mutex`, handle collisions in the ABI16 object list, notifier heap leaks, and invalid class/runlist translation for old userspace. Channel allocation mixes GEM, VMM, scheduler, and NVIF object state, so partial-failure cleanup must stay in sync with every newly allocated resource.

## Test/Build Signals
Build signals include exported ABI16 ioctl prototypes in `nouveau_abi16.h`, UAPI struct sizes passed through DRM ioctl handlers, and compile coverage of NVIF class constants. Runtime signals are legacy userspace exercising getparam, channel allocation/free, grobj allocation, notifier allocation, gpuobj free, and `NVIF_IOCTL_V0_*` compatibility paths; no local selftest appears in this file.
