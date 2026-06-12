# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_uvmm.c

## Purpose
Implements Nouveau's userspace GPU virtual memory manager for the VM_BIND UAPI. It creates raw NVIF VMM address spaces, tracks GPUVA mappings with DRM GPUVM, supports sparse regions, and runs bind/unbind operations through `nouveau_job`.

## Important APIs/data structures
Key entry points are `nouveau_uvmm_ioctl_vm_init()`, `nouveau_uvmm_ioctl_vm_bind()`, `nouveau_uvmm_fini()`, `nouveau_uvmm_bo_map_all()`, and `nouveau_uvmm_bo_unmap_all()`. Internal state centers on `nouveau_uvmm`, `nouveau_uvma`, `nouveau_uvma_region`, `nouveau_uvmm_bind_job`, and per-operation `bind_job_op`. Sparse regions live in a maple tree; mappings live in DRM GPUVA/GPUVM structures.

## Control flow
VM init validates kernel-managed range, initializes DRM GPUVM, then constructs an NVIF raw VMM. VM bind copies user ops/sync arrays, builds a bind job, validates handles/ranges/sparse conflicts, prepares GPUVA state-machine operations under `uvmm->mutex`, locks BO reservations with `drm_gpuvm_exec`, links/unlinks GPUVAs, then asynchronously runs raw map/unmap commands. Cleanup releases GPUVA ops, GEM refs, sparse refs, and job refs.

## Dependencies
Depends on DRM GPUVM, GEM/TTM BO reservations, Nouveau job scheduling, NVIF VMM/mem classes, `nouveau_bo_validate()`, and raw GF100-style VMM map arguments.

## Integration points
Called from Nouveau DRM ioctls and BO move paths. It coordinates with `nouveau_vmm`, `nouveau_mem`, `nouveau_gem`, sync objects, scheduler fences, and DMA reservation fences.

## Risks
Atomicity depends on correct unwind across DRM GPUVA operations and raw VMM page-table gets. Sparse-region dirty/completion handling can deadlock or leak refs if jobs fail mid-flight. Page-size fallback must stay compatible with userspace-provided alignment and BO placement.

## Test/build signals
Build requires DRM GPUVM and NVIF raw VMM interfaces. Useful tests are VM_BIND map/unmap/remap/sparse ioctl coverage, BO eviction/remap stress, concurrent sparse unbind/map workloads, and suspend/close cleanup leak checks.
