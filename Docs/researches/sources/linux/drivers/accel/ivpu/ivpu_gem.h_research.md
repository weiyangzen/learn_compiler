# Research: sources/linux/drivers/accel/ivpu/ivpu_gem.h

## Purpose
Declares the IVPU GEM/BO abstraction that bridges DRM shmem objects, VPU virtual address allocation, MMU mapping, and ioctl entry points for buffer management.

## Important APIs/Data Structures
- `struct ivpu_bo` extends `drm_gem_shmem_object` with MMU context, BO list linkage, DRM MM node, VPU address, flags, job status, context ID, and `mmu_mapped`.
- Public BO lifecycle APIs: `ivpu_bo_bind`, `ivpu_bo_create`, `ivpu_bo_create_runtime`, `ivpu_bo_create_global`, `ivpu_bo_free`, and `ivpu_bo_unbind_all_bos_from_context`.
- GEM hooks and ioctls: `ivpu_gem_create_object`, `ivpu_gem_prime_import`, `ivpu_bo_create_ioctl`, `ivpu_bo_info_ioctl`, `ivpu_bo_wait_ioctl`, `ivpu_bo_create_from_userptr_ioctl`.
- Debug/reporting helpers: `ivpu_bo_list` and `ivpu_bo_list_print`.
- Inline helpers convert between DRM and IVPU BOs, expose CPU/VPU address translation, query flags, and detect snooping or mappability.

## Control Flow
The header exposes the key BO flow:
1. Allocate a GEM object.
2. Assign a VPU address in an MMU context.
3. Bind backing pages into the VPU MMU.
4. Optionally map to CPU space.
5. Expose handles and metadata to user space.
6. Unbind and free on teardown.

## Dependencies
- Includes DRM GEM, GEM shmem, and DRM MM headers.
- Depends on `ivpu_drv.h` types and MMU context definitions through transitive includes.

## Integration Points
- Used by firmware allocation, IPC shared buffers, user BO ioctls, debugfs BO listing, and MMU teardown logic.
- Bridges imported dma-bufs and driver-owned shmem allocations through a common `struct ivpu_bo`.

## Risks
- BOs combine DRM lifetime, MMU mapping, and device address-space state, so ordering bugs are easy to introduce.
- Inline CPU/VPU address conversion helpers trust the BO bounds; misuse with stale mappings would be dangerous.

## Test/Build Signals
- Build signal is broad because many modules consume BO APIs.
- Runtime signals include successful BO creation, mapping, dma-buf import, wait semantics, and clean context teardown without leaked mappings.
