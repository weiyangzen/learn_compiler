# Research: sources/linux/drivers/gpu/drm/msm/msm_gem_vma.c

## Purpose
This file manages GPU virtual address mappings for MSM GEM objects. It supports kernel-managed VMs, userspace-managed VM_BIND address spaces, asynchronous page-table update jobs, mapping logs, and VM teardown.

## Important APIs/Data Structures
The key public functions are `msm_gem_vm_create()`, `msm_gem_vm_close()`, `msm_gem_vma_new()`, `msm_gem_vma_map()`, `msm_gem_vma_unmap()`, `msm_gem_vma_close()`, `msm_gem_vm_unusable()`, and `msm_ioctl_vm_bind()`. Important internal structures are `struct msm_vm_map_op`, `struct msm_vm_unmap_op`, `struct msm_vm_op`, and `struct msm_vm_bind_job`. `struct msm_gem_vm` is accessed through `to_msm_vm()` and contains MMU state, DRM GPUVM state, mapping logs, scheduler state, and preallocation throttling.

## Control Flow
Synchronous map/unmap functions call `vm_map_op()` or `vm_unmap_op()` under `mmu_lock` when needed. For VM_BIND, `msm_ioctl_vm_bind()` validates operations, gets GEM references, counts and allocates page-table memory, locks the VM and objects, pins BO pages, translates requested operations through DRM GPUVM split/remap state-machine callbacks, arms a scheduler job, and pushes it. `msm_vma_job_run()` applies queued map/unmap operations to the MMU and marks the VM unusable if page-table updates fail.

## Dependencies
It depends on DRM GPUVM, DRM exec locking, DRM scheduler, DRM syncobjs, sync files, DMA fences, MSM GEM page/pin helpers, MSM MMU functions, and Adreno PRR support for `MAP_NULL` operations.

## Integration Points
Submit uses these VMs through `msm_context_vm()` and validates VM_BIND mappings before enqueue. GPU recovery reads the VM log and marks user-managed VMs unusable after faults. IOMMU page-table preallocation in `msm_iommu.c` is driven through the `msm_mmu_funcs` hooks used here.

## Risks
VM_BIND partially modifies software VM state before asynchronous page-table application, so failures can leave undefined mappings and intentionally poison the VM. Page-table preallocation throttling is capped by in-flight count and can block. In-place remaps only update flags and avoid page-table churn, but depend on strict equality checks. Close waits for `last_fence`, stops the scheduler, and must lock objects while tearing down remaining mappings.

## Test/Build Signals
Signals include VM_BIND ioctl tests for alignment, invalid handles, MAP_NULL without PRR, sparse mappings, overlapping map/unmap/remap, syncobj/fence outputs, and unusable VM `EPIPE` behavior. Build requires DRM GPUVM state-machine callbacks and MMU preallocation hooks.
