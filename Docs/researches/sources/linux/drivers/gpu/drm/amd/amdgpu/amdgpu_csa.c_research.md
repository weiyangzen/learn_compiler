# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_csa.c

## Purpose

This file manages the static context save area (CSA) buffer used by AMDGPU, especially for SR-IOV graphics preemption support. It allocates a kernel BO for the CSA, computes the reserved CSA virtual address, maps the BO into a VM at that address, and removes the mapping during teardown.

## Important APIs and Data Structures

- `amdgpu_csa_vaddr()` returns the sign-extended reserved virtual address from `AMDGPU_VA_RESERVED_CSA_START(adev)`.
- `amdgpu_allocate_static_csa()` creates a kernel BO, zeroes it, and records the CPU pointer in `adev->virt.csa_cpu_addr`.
- `amdgpu_free_static_csa()` frees the kernel BO.
- `amdgpu_map_static_csa()` reserves the VM page directory and CSA BO, adds a BO VA, and maps it readable, writable, and executable.
- `amdgpu_unmap_static_csa()` reserves the same objects, unmaps the VA, and deletes the BO VA.

## Control Flow

Allocation creates the BO and CPU mapping up front. VM initialization calls the map helper with the target VM, CSA BO, BO VA out-pointer, reserved VA, and size. The helper uses `drm_exec_until_all_locked()` to acquire the VM page-directory lock and BO lock with contention retry, then installs a VM mapping. Unmap follows the same reservation pattern, removes the mapping, and deletes the BO VA.

## Dependencies

The file depends on DRM exec, AMDGPU BO kernel allocation/free helpers, AMDGPU VM locking and BO-VA mapping APIs, GMC sign extension, and SR-IOV/virtualization fields under `adev->virt`.

## Integration Points

- VM initialization maps the CSA for each relevant process VM.
- Command submission can pass CSA VA metadata through CP GFX shadow chunks.
- Virtualization/preemption firmware expects the CSA to be available at the reserved GPU VA.

## Risks

- The allocation helper checks only `*bo` after `amdgpu_bo_create_kernel()` and does not directly propagate a nonzero return value, so allocation-call semantics should be verified if this code is changed.
- Mapping must be installed at the exact reserved address and with the expected permissions or firmware preemption can fail.
- Lock ordering relies on `drm_exec`; bypassing it would risk VM/BO deadlocks.
- On map failure after `amdgpu_vm_bo_add()`, the code deletes the BO VA; callers still need to avoid using stale out-pointers.

## Test and Build Signals

- Build requires current `amdgpu_vm_bo_map/unmap/add/del` and `drm_exec` APIs.
- Runtime validation should cover VM init/fini on SR-IOV-capable configurations, CSA VA visibility, and command submissions that use CP GFX shadow/CSA metadata.
- Error injection should test BO allocation failure, VM lock contention, map failure, and unmap failure.
