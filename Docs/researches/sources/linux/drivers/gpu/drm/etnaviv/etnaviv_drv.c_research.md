# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_drv.c

## Purpose
This file is the main Etnaviv DRM driver entry point. It registers platform drivers, binds GPU components into one DRM render device, manages per-open contexts, exposes debugfs and ioctls, and registers the DRM device.

## Important APIs/Data Structures
Important static operations include `etnaviv_open`, `etnaviv_postclose`, ioctl handlers for parameters, GEM creation/info/cpu prep/fini/userptr/waits/perfmon, `etnaviv_bind`, `etnaviv_unbind`, platform probe/remove, and module init/exit. Key data structures are `struct etnaviv_drm_private`, `struct etnaviv_file_private`, the `etnaviv_ioctls[]` table, `file_operations fops`, `drm_driver etnaviv_drm_driver`, `component_master_ops`, and `platform_driver` records.

## Control Flow
Module init initializes command validation, registers the GPU platform driver and master platform driver, then creates a virtual `etnaviv` platform device when an available `vivante,gc` DT node exists. Probe builds a component match list, configures DMA masks, applies OF DMA config, and registers the component master. Bind allocates the DRM device and private state, configures DMA segment limits and shmem allocation masks, creates the command-buffer suballocator, binds all GPU components, initializes detected GPUs, and registers the DRM device. Open allocates a file context, assigns an xarray ID, creates an IOMMU context, and initializes scheduler entities per GPU. Postclose destroys entities, drops the MMU context, erases the active context, and frees private state.

## Dependencies
The file depends on Linux component framework, platform bus, device tree matching, DMA configuration, DRM core, DRM ioctl/debugfs/file/PRIME helpers, GPU scheduler entities, Etnaviv GPU/MMU/GEM/perfmon/cmdbuf modules, and generated UAPI in `drm/etnaviv_drm.h`.

## Integration Points
This is the integration hub for the local driver: `etnaviv_gpu_driver` supplies child GPU components, `etnaviv_ioctl_gem_submit` handles execution, GEM helpers create and manage buffer objects, MMU contexts are per DRM file, and debugfs hooks expose GPU, GEM, MM, MMU, and ring state.

## Risks
Resource unwinding spans DRM allocation, private state, component binding, command-buffer suballocation, xarray contexts, and platform devices. Per-open scheduler entities must match available GPU pipes. DMA mask assumptions are important because early command buffers and TLBs require 32-bit coherent addresses even though some bases can be 40-bit. Validation of ioctl flags and user pointers is a userspace security boundary.

## Test/Build Signals
Build signals include successful linkage of all objects listed in the Makefile and registration of module aliases. Runtime signals include render node creation, successful open/close without leaks, valid ioctl responses, debugfs entries, component bind/unbind logs, and clean removal through module exit.
