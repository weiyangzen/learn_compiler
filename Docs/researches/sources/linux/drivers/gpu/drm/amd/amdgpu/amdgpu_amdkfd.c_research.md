# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.c

## Purpose
`amdgpu_amdkfd.c` is the bridge between the AMDGPU kernel graphics driver and AMDKFD compute driver. It initializes KFD, exposes GPU resources, forwards interrupts and reset events, allocates shared memory objects, reports firmware/memory/PCIe properties, submits test IBs, and wraps KFD scheduler/process control.

## Important APIs/Data Structures
- Global state includes `amdgpu_amdkfd_total_mem_size` and `kfd_initialized`.
- Lifecycle APIs include `amdgpu_amdkfd_init()`, `amdgpu_amdkfd_fini()`, `amdgpu_amdkfd_device_probe()`, `amdgpu_amdkfd_device_init()`, and `amdgpu_amdkfd_device_fini_sw()`.
- KFD integration uses `struct kgd2kfd_shared_resources`, `adev->kfd`, `kgd2kfd_*` entry points, and a DRM client named `kfd`.
- Memory helpers include `amdgpu_amdkfd_alloc_kernel_mem()`, `amdgpu_amdkfd_free_kernel_mem()`, `amdgpu_amdkfd_alloc_gws()`, `amdgpu_amdkfd_free_gws()`, and `amdgpu_amdkfd_get_dmabuf_info()`.
- Runtime helpers expose firmware versions, local memory info, GPU clock counters, engine clock, PCIe bandwidth, KFD VMID checks, atomics support, RAS poison handlers, HIQ unmapping, scheduler stop/start, compute activity, and SQ perfmon config.

## Control Flow
Global init records system memory and calls `kgd2kfd_init()`. Device probe creates the KFD device if KFD is initialized. Device init computes shared resources, including VMID bitmap, MEC queue bitmap, GPUVM size, render minor, SDMA doorbell index, MES flag, doorbell aperture, and non-CP doorbell range, then calls `kgd2kfd_device_init()` and initializes reset work. Suspend/resume and reset wrappers call into KFD when `adev->kfd.dev` is present. Memory allocation creates AMDGPU BOs, reserves, pins, binds GART, maps CPU pointers, and unwinds on failure.

## Dependencies
The file depends on AMDKFD interfaces, AMDGPU GFX/DMA-BUF/BO/IB/job/ring/VM/RAS/UMC/reset/XGMI subsystems, DRM client and dma-buf APIs, TTM, PCIe capability constants, PSP SQ perfmon configuration, kernel workqueues, and KFD UAPI allocation flags.

## Integration Points
The Makefile always adds `amdgpu_amdkfd.o`, and additional KFD implementation objects are added under `CONFIG_HSA_AMD`. AMDGPU owns hardware discovery, BO allocation, rings, doorbells, reset domains, and interrupts; KFD consumes those through this bridge. RAS poison handling is forwarded to UMC, and reset requests are scheduled through AMDGPU reset domains.

## Risks
- Doorbell ownership changes when MES is enabled; KFD receives only the aperture base while AMDGPU manages the space.
- Queue bitmap computation assumes only the first MEC can have compute queues.
- BO allocation has multiple cleanup labels; missing an unwind step would leak pinned or mapped memory.
- `amdgpu_amdkfd_submit_ib()` assigns a VMID directly and notes it only works for NO_HWS-style assumptions.
- `amdgpu_amdkfd_unmap_hiq()` allocates temporary ring structures and submits KIQ packets under ring lock; readiness and reset checks are essential.
- Total memory accounting is global and adjusted during device init/fini, so mismatched lifecycle calls skew KFD limits.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_HSA_AMD`. Runtime signals include successful `kgd2kfd_device_init()`, correct ROCm/KFD node exposure, working doorbells and compute queue scheduling, KFD suspend/resume/reset callbacks, dmabuf import metadata, successful kernel memory allocation, HIQ unmap ring tests, and correct scheduler stop/start behavior.
