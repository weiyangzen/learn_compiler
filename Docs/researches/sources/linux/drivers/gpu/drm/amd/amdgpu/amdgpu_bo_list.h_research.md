# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_bo_list.h

## Purpose
This header defines the AMDGPU BO-list data structures, iteration macros, and helper prototypes used by command submission and BO-list ioctl code.

## Important APIs/Data Structures
- `struct amdgpu_bo_list_entry` stores one BO, optional BO VA, priority, optional HMM range, and a user invalidation flag.
- `struct amdgpu_bo_list` stores RCU and kref lifetime state, special resource BO pointers (`gds_obj`, `gws_obj`, `oa_obj`), `first_userptr`, total entry count, a command-submission mutex, and a counted flexible array of entries.
- Prototypes expose list lookup/put, userspace entry-array creation, and list creation.
- `amdgpu_bo_list_for_each_entry()` iterates all entries; `amdgpu_bo_list_for_each_userptr_entry()` iterates only entries from `first_userptr` to `num_entries`.

## Control Flow
- The header has no runtime flow. It defines iteration boundaries that depend on `amdgpu_bo_list_create()` placing ordinary BOs before `first_userptr` and userptr BOs at/after it.

## Dependencies
- Includes DRM UAPI definitions from `drm/amdgpu_drm.h`.
- Forward declares AMDGPU, DRM file, BO, BO VA, HMM range, and file-private types.
- Implementation is provided by `amdgpu_bo_list.c`; command submission code consumes the structure and macros.

## Integration Points
- BO-list ioctl code creates and manages these structures.
- Command submission code uses `bo_list_mutex`, iterates all entries for reservation/validation, and separately iterates userptr entries for HMM invalidation handling.
- Special GDS/GWS/OA pointers integrate command submissions with ASIC resource objects.

## Risks
- The flexible array uses `__counted_by(num_entries)`; allocation must match the exact entry count.
- Any change to entry partitioning must update `first_userptr` semantics and both iteration macros.
- Lifetime relies on kref plus RCU in the implementation; consumers must not retain raw pointers without a reference.

## Test/Build Signals
- Header coverage comes from AMDGPU BO-list implementation and command submission builds.
- Static analysis should verify flexible-array allocation, iterator bounds, and lock/ref usage around `struct amdgpu_bo_list`.
