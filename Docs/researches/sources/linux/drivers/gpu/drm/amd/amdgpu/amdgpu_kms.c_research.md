# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_kms.c

## Purpose
`amdgpu_kms.c` implements core KMS-facing driver entry points and the main userspace information ioctl. It handles device load/unload, global GPU instance registration, per-file open/postclose lifecycle, vblank callbacks, firmware debugfs output, and a broad set of `AMDGPU_INFO_*` queries.

## Important APIs/Data Structures
- `amdgpu_driver_load_kms()`, `amdgpu_driver_unload_kms()`, and `amdgpu_driver_release_kms()` wrap device init/fini, ACPI, and software cleanup.
- `amdgpu_register_gpu_instance()` and `amdgpu_unregister_gpu_instance()` maintain `mgpu_info`.
- `amdgpu_info_ioctl()` is the central userspace query dispatcher.
- `amdgpu_hw_ip_info()` reports ring availability, IP versions, IB alignment, and user queue slots.
- `amdgpu_firmware_info()` maps firmware query IDs to stored version/feature fields.
- `amdgpu_driver_open_kms()` and `amdgpu_driver_postclose_kms()` manage `amdgpu_fpriv`, PASID, VM, CSA, seq64, user queues, event fences, contexts, and BO lists.
- Vblank callbacks are `amdgpu_get_vblank_counter_kms()`, `amdgpu_enable_vblank_kms()`, and `amdgpu_disable_vblank_kms()`.

## Control Flow
Load calls `amdgpu_device_init()`, detects runtime PM mode, runs ACPI setup, and reports smart-shift status. The info ioctl validates the output pointer/size, switches on query type, fills stack or allocated result structures, and copies bounded bytes to userspace. Open flushes delayed init, rejects devices disabled by RAS, runtime-resumes the device, allocates file-private state, allocates PASID, initializes XCP/VM/PRT/CSA/seq64/user queues/events/contexts, then stores `driver_priv`. Postclose reverses this by freeing media handles, unmapping CSA/seq64, removing PRT VA, finalizing contexts/VM, freeing PASID, dropping BO lists, and releasing runtime PM.

## Dependencies
This file depends on DRM core, GEM/TTM memory accounting, runtime PM, PCI, ACPI, display helpers, AMDGPU device/VM/context/userq/RAS/reset/KFD/media/power-management helpers, firmware metadata structures, and userspace ABI structures from `drm/amdgpu_drm.h`.

## Integration Points
Mesa, Vulkan, ROCm, display servers, and diagnostic tools use `amdgpu_info_ioctl()` for capabilities, firmware, memory, sensors, VBIOS, video caps, GPUVM fault state, and user queue metadata. DRM file open/close ties process state to GPU VM and PASID lifetime. Vblank callbacks integrate display timing with DRM core and IRQ reference counting.

## Risks
`amdgpu_info_ioctl()` is ABI-sensitive; struct sizing, copy bounds, and query validation must remain stable. Many results depend on optional function pointers and hardware generation checks. Open error paths must free partially initialized state in the right order. Vblank counter adjustment relies on stable scanout position reads. Some HW IP count paths differ under XCP partitioning.

## Test/Build Signals
Build coverage should include DC/debugfs/userq/RAS configurations. Runtime tests should cover all ioctl query families, invalid query arguments, XCP-partitioned devices, open/close under runtime PM, RAS-disabled devices, vblank enable/disable, firmware debugfs output, and memory accounting before/after allocations.
