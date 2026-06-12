# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_object.h

## Purpose

`amdgpu_object.h` declares the AMDGPU buffer object model and public BO helper API. It bridges driver code to DRM GEM and TTM by defining BO containers, VM mapping structures, creation parameters, inline reservation/reference helpers, memory-domain conversion, and exported function prototypes.

## Important APIs/data structures

- `struct amdgpu_bo_param` captures allocation inputs: size, byte alignment, domains, preferred domain, flags, TTM type, wait behavior, external reservation object, custom destroy callback, and XCP partition selection.
- `struct amdgpu_bo` embeds `struct ttm_buffer_object` and stores preferred/allowed domains, TTM placements, flags, VM/KFD/MMU notifier links, parent BO reference, and XCP partition id.
- `struct amdgpu_bo_user` extends `amdgpu_bo` with tiling and metadata fields for userspace GEM BOs.
- `struct amdgpu_bo_vm` extends `amdgpu_bo` with flexible VM BO base entries for GPU page-table related allocations.
- `struct amdgpu_bo_va` and `struct amdgpu_bo_va_mapping` model BO virtual-address mappings in a VM, including valid/invalid lists, interval tree nodes, last page-table update fence, queue references, and user queue mapping state.
- Inline helpers include `ttm_to_amdgpu_bo`, `amdgpu_mem_type_to_domain`, `amdgpu_bo_reserve`, `amdgpu_bo_unreserve`, `amdgpu_bo_size`, `amdgpu_bo_ngpu_pages`, `amdgpu_bo_gpu_page_alignment`, `amdgpu_bo_mmap_offset`, `amdgpu_bo_explicit_sync`, and `amdgpu_bo_encrypted`.

## Control flow

Callers populate `amdgpu_bo_param` and invoke one of the creation functions declared here. The implementation fills `struct amdgpu_bo` placement state and embeds it in the right larger object. Callers reserve with `amdgpu_bo_reserve`, perform placement/mapping/pinning operations, and release with `amdgpu_bo_unreserve` or reference helpers.

VM mapping control flow uses `amdgpu_bo_va` as the object-to-VM binding and `amdgpu_bo_va_mapping` entries to represent address ranges. Some fields are protected by BO reservation, while others require the VM page-directory reservation lock; the comments define those locking boundaries.

## Dependencies

- Includes `drm/amdgpu_drm.h`, `amdgpu.h`, and `amdgpu_res_cursor.h`.
- Uses TTM types such as `ttm_buffer_object`, `ttm_place`, `ttm_placement`, `ttm_bo_kmap_obj`, and `ttm_bo_type`.
- Uses DRM GEM VMA helpers, `dma_resv`, `dma_fence`, Linux lists/rbtree, atomics, and optionally `mmu_interval_notifier`.
- Depends on AMDGPU domain constants and private placement ids such as VRAM, GTT, CPU, GDS, GWS, OA, DOORBELL, and PREEMPT.

## Integration points

- Almost every AMDGPU subsystem that allocates GPU-visible memory includes this header.
- GEM ioctl code uses user BO creation, tiling, metadata, mmap offset, and explicit-sync/encrypted checks.
- PSP, firmware, ring, VM, display, and KFD code use kernel BO creation, reservation, pinning, mapping, GPU offsets, and fencing.
- VM code uses the BO VA structures and mapping lists/rbtree contracts.
- Memory accounting and fdinfo consumers use placement helpers declared here.

## Risks

- The header encodes locking rules for VM mappings; using the wrong reservation lock can race unmap, page-table updates, or user queue access.
- `AMDGPU_BO_MAX_PLACEMENTS` is three, so implementation changes that add simultaneous placements must maintain that invariant.
- `AMDGPU_AMDKFD_CREATE_USERPTR_BO` occupies bit 63 and is a private internal flag; confusion with UAPI flags would be risky.
- Inline `amdgpu_bo_reserve` logs reserve failures except interrupted waits; callers need to propagate `-ERESTARTSYS` correctly to userspace.
- Container conversions (`to_amdgpu_bo_user`, `to_amdgpu_bo_vm`) require that the underlying BO was allocated with the matching larger structure.

## Test/build signals

- Compile coverage checks include TTM, DRM GEM, optional `CONFIG_MMU_NOTIFIER`, and all declared prototypes matching implementations.
- Runtime signals are reservation failures, object mmap offsets, correct domain conversions, and VM mapping lifecycle under BO movement.
- Header changes should be validated by building broad AMDGPU configurations because this file is widely included.
