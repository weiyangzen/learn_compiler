# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_hmm.c

## Purpose
`amdgpu_hmm.c` implements HMM/MMU interval notifier support for AMDGPU userptr buffer objects. It tracks CPU address-space invalidations, waits for GPU use of affected pages to finish for graphics userptrs, delegates HSA/KFD userptr invalidation to KFD eviction, and provides range faulting/validation helpers for mirrored CPU pages.

## Important APIs/Data Structures
- `amdgpu_hmm_register` inserts a `mmu_interval_notifier` for a BO at a user virtual address, choosing GFX or HSA invalidation ops depending on `bo->kfd_bo`.
- `amdgpu_hmm_unregister` removes the notifier if it was installed.
- `amdgpu_hmm_range_get_pages` allocates HMM PFN storage, faults a range in chunks up to `MAX_WALK_BYTE`, and records notifier sequence information.
- `amdgpu_hmm_range_valid` checks whether the range remains valid against the notifier sequence.
- `amdgpu_hmm_range_alloc` and `amdgpu_hmm_range_free` manage `struct amdgpu_hmm_range` and BO references.

## Control Flow
GFX invalidation rejects non-blockable invalidations, locks `adev->notifier_lock`, updates the interval sequence, waits for BO reservation fences with bookkeeping usage, unlocks, and reports wait failures. HSA invalidation rejects non-blockable invalidations and calls `amdgpu_amdkfd_evict_userptr`. Range acquisition allocates a PFN array, initializes `struct hmm_range`, then loops over the requested range in large chunks. Each chunk reads the notifier sequence, calls `hmm_range_fault`, retries `-EBUSY` until timeout, and restores the original start/PFN pointer on success.

## Dependencies
The file includes Linux firmware/module headers, DRM base headers, `amdgpu.h`, `amdgpu_amdkfd.h`, and `amdgpu_hmm.h`. It depends on `CONFIG_HMM_MIRROR` build context, HMM range fault APIs, MMU interval notifiers, DMA reservation fences, KFD eviction helpers, and AMDGPU BO reference handling.

## Integration Points
Userptr BO creation and migration paths register/unregister notifiers. Command submission and VM update paths can use HMM range helpers to fault and validate CPU pages before mapping them for GPU access. KFD userptr handling integrates through the HSA invalidation callback.

## Risks
Invalidation callbacks must not sleep when the MMU notifier range is non-blockable. Range faulting can allocate large PFN arrays proportional to page count. `hmm_range->hmm_pfns` is advanced during chunking and must be restored before returning. Failure paths must free PFNs and convert persistent `-EBUSY` to `-EAGAIN`. BO notifier state is set to NULL on failed registration to prevent invalid removal.

## Test/Build Signals
Build coverage depends on HMM/MMU notifier APIs and `CONFIG_HMM_MIRROR`; the header supplies stubs when HMM mirror is disabled. Runtime signals include successful userptr registration, no MMU invalidation deadlocks, expected `-EAGAIN` on busy range faults, and valid range checks before GPU access.
