# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_fence.c

## Purpose

This file implements AMDKFD eviction fences. These fences prevent TTM from moving KFD-owned BOs until the owning KFD process queues, or an SVM range BO, can be evicted and the fence signaled.

## Important APIs/Data Structures

- `struct amdgpu_amdkfd_fence` is defined in `amdgpu_amdkfd.h` and embeds `struct dma_fence`, an `mm_struct` reference, a spinlock, timeline name, optional `svm_range_bo`, and KFD context id.
- `amdgpu_amdkfd_fence_create()` allocates the fence, grabs the process `mm`, records the current task name, stores SVM/context state, and initializes the embedded `dma_fence`.
- `to_amdgpu_amdkfd_fence()` safely converts a generic `dma_fence` to this fence type only when the ops pointer matches.
- `amdkfd_fence_enable_signaling()` is the key eviction hook; it schedules process eviction/restore or SVM BO eviction before the fence can signal.
- `amdkfd_fence_release()` drops the `mm` reference and frees the fence through RCU.
- `amdkfd_fence_check_mm()` detects whether a fence belongs to a specific `mm`, except SVM BO fences always return false for this check.
- `amdkfd_fence_ops` supplies dma-fence driver name, timeline name, signaling, and release callbacks.

## Control Flow

- Fence creation is usually associated with a KFD process or SVM BO that owns memory needing eviction coordination.
- When TTM/GPU scheduler needs to wait for BO movement, dma-fence signaling is enabled. If the fence is already signaled, the path returns success immediately.
- Non-SVM process eviction calls `kgd2kfd_schedule_evict_and_restore_process()` with the owning `mm`, context id, and fence.
- SVM BO eviction calls `svm_range_schedule_evict_svm_bo()`.
- Release happens when the last dma-fence reference drops, returning the `mm` reference and freeing memory after RCU grace.

## Dependencies

- Uses Linux dma-fence, spinlock, atomic sequence numbering, scheduler, slab allocation, RCU free, and MM reference helpers.
- Depends on `amdgpu_amdkfd.h` for the fence structure and KGD-to-KFD eviction callback declarations.
- Depends on `kfd_svm.h` for SVM range eviction integration.

## Integration Points

- TTM BO eviction and AMDGPU BO movement consume these fences to coordinate with user-mode compute queues.
- KFD process eviction/restore is initiated through the `kgd2kfd_schedule_evict_and_restore_process()` callback.
- SVM memory overcommitment uses the same fence type but routes signaling to SVM-specific eviction.

## Risks

- The fence owns an `mm_struct` reference; missing release would leak process memory-management state, while early release would create use-after-free risk.
- `enable_signaling` returns true only when scheduling eviction succeeds, so callback return conventions are critical.
- SVM and non-SVM fences intentionally differ in `amdkfd_fence_check_mm()` behavior; treating them the same could block valid overcommitment.
- The fence is freed with RCU, so consumers must respect dma-fence lifetime rules.

## Test/Build Signals

- Build signal: compilation validates dma-fence ops signatures and KFD/SVM callback availability.
- Runtime signal: VRAM pressure causing KFD BO eviction should schedule process eviction/restore and eventually signal fences.
- SVM signal: SVM BO eviction under overcommitment should route through `svm_range_schedule_evict_svm_bo()`.
- Failure signal: stalled BO moves, unsignaled fences, or leaked `mm` references indicate eviction-fence integration problems.
