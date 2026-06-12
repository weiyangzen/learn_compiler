# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_csa.h

## Purpose

This header declares the AMDGPU static context save area manager API and defines the default CSA size. It is the interface used by VM and virtualization code to allocate, map, unmap, and free the static CSA buffer.

## Important APIs and Data Structures

- `AMDGPU_CSA_SIZE` is the default static CSA size, 128 KiB.
- `amdgpu_get_total_csa_size()` is declared as the total CSA-size query API.
- `amdgpu_csa_vaddr()` reports the reserved GPU VA for CSA mapping.
- `amdgpu_allocate_static_csa()` and `amdgpu_free_static_csa()` own the backing BO lifecycle.
- `amdgpu_map_static_csa()` and `amdgpu_unmap_static_csa()` own VM mapping lifecycle for a supplied BO and VA.

## Control Flow

The header has no executable flow. Typical use is allocate a static CSA BO during device or virtualization setup, map it into a VM during VM initialization, use the reserved VA for submissions/preemption metadata, unmap during VM teardown, and free during device teardown.

## Dependencies

The prototypes rely on AMDGPU device, BO, VM, and BO-VA types being visible through normal AMDGPU include order.

## Integration Points

- VM setup and teardown paths.
- SR-IOV graphics preemption and CP shadow/CSA submission metadata.
- Device virtualization state through `adev->virt`.

## Risks

- The header declares `amdgpu_get_total_csa_size()`, but this listed implementation file does not define it; the definition must exist elsewhere or link will fail when referenced.
- The fixed size and reserved VA contract must stay aligned with firmware expectations.
- Callers must preserve BO/BO-VA ownership discipline across map and unmap.

## Test and Build Signals

- Link checks should verify every declared function is defined in the broader AMDGPU build.
- Runtime tests should confirm the CSA BO is mapped at `amdgpu_csa_vaddr()` and removed cleanly.
- SR-IOV or preemption tests are the strongest behavioral signal.
