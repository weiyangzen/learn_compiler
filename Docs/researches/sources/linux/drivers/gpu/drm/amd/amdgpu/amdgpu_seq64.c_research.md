# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_seq64.c

## Purpose
This file implements the AMDGPU seq64 allocator: a shared GTT BO containing many 64-bit slots mapped at a reserved GPU virtual address range. It supports user queue fence memory, TLB counters, and VM update sequence storage.

## Important APIs/Data Structures
Key APIs are `amdgpu_seq64_init`, `amdgpu_seq64_fini`, `amdgpu_seq64_alloc`, `amdgpu_seq64_free`, `amdgpu_seq64_map`, and `amdgpu_seq64_unmap`. The implementation uses `adev->seq64`, `struct amdgpu_seq64`, reserved VA macros, bitmap allocation state, `struct amdgpu_bo_va`, `struct amdgpu_vm`, and DRM execution locking.

## Control Flow
Initialization creates one GTT kernel BO sized to `AMDGPU_VA_RESERVED_SEQ64_SIZE`, zeros it, sets the slot count to `AMDGPU_MAX_SEQ64_SLOTS`, and clears the bitmap. Allocation finds the first zero bit, marks it used, and computes process VA, optional GPU address, and CPU pointer for that slot. Free computes the bit position from VA and clears it if in range. Mapping locks the VM page directory and BO with `drm_exec`, adds the BO to the VM, maps it at the reserved seq64 VA base with readable/UC flags, and updates the VM BO. Unmap locks the same objects and removes the BO VA.

## Dependencies
The file depends on AMDGPU core, AMDGPU VM APIs, BO allocation/free helpers, GMC address sign extension, reserved VA macros, DRM exec locking, and Linux bitmap helpers.

## Integration Points
User queue and VM-related code allocate individual 64-bit slots from this pool and map the backing BO into per-process VMs through `fpriv->seq64_va`. GPU commands can reference the GPU address while userspace or CPU code can access the CPU pointer.

## Risks
Allocation/free bitmap operations are not locally locked in this file, so callers must provide synchronization if concurrent allocations are possible. `amdgpu_seq64_free` takes a parameter named `va` in the implementation but `gpu_addr` in the header, which can confuse callers about the expected address domain; the implementation expects the reserved VA. Mapping failure must delete the BO VA to avoid leaks, which this file handles for map/update failures.

## Test/Build Signals
Runtime signals include successful seq64 BO allocation during device init, `-ENOSPC` after all slots are used, correct VM mapping at the reserved VA range, and clean unmap on file-private teardown. Build signals include reserved VA macro availability and VM API signature compatibility.
