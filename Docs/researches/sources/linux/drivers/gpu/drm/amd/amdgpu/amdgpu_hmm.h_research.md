# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_hmm.h

## Purpose
`amdgpu_hmm.h` declares AMDGPU HMM range and MMU interval notifier helpers for userptr buffer objects. It also provides no-op/error stubs when HMM mirror support is not built into the kernel.

## Important APIs/Data Structures
- `struct amdgpu_hmm_range` wraps `struct hmm_range` and an associated `struct amdgpu_bo`.
- `amdgpu_hmm_range_get_pages` faults and records CPU pages for GPU use.
- `amdgpu_hmm_range_valid` validates notifier sequence state.
- `amdgpu_hmm_range_alloc` and `amdgpu_hmm_range_free` manage range objects.
- `amdgpu_hmm_register` and `amdgpu_hmm_unregister` manage BO notifier registration.

## Control Flow
With `CONFIG_HMM_MIRROR`, the declared functions are implemented in `amdgpu_hmm.c`. Without it, registration emits a one-time DRM warning and returns `-ENODEV`, validation returns false, allocation returns NULL, and unregister/free are empty. This lets callers compile while making runtime HMM support explicit.

## Dependencies
The header includes Linux types, HMM, rwsem, workqueue, interval tree, and MMU notifier headers. It assumes AMDGPU BO types are visible from includers and uses DRM warning helpers in the stub path.

## Integration Points
This header is used by AMDGPU userptr and memory-management code that needs to track CPU page-table invalidations and fault CPU pages for GPU mappings. It is also part of the KFD/userptr integration path through the implementation file.

## Risks
Callers must handle stub failures when HMM mirror is disabled. The range object owns a BO reference and HMM PFN storage in the enabled implementation, so allocation/free pairing matters. Validation must be checked before using previously faulted PFNs after possible CPU address-space invalidations.

## Test/Build Signals
Build signals differ by `CONFIG_HMM_MIRROR`. Runtime signals include the one-time warning on unsupported kernels, successful notifier registration on supported kernels, and false validation for NULL or invalidated ranges.
