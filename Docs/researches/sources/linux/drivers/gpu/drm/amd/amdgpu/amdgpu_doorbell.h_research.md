# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_doorbell.h

## Purpose
`amdgpu_doorbell.h` defines AMDGPU doorbell state, per-engine doorbell index layout, ASIC-specific doorbell assignment enums, and helper prototypes/macros for reading, writing, initializing, and allocating doorbells.

## Important APIs and Data Structures
- `struct amdgpu_doorbell` records the doorbell BAR base/size, number of kernel-reserved doorbells, the kernel doorbell BO, and CPU mapping.
- `struct amdgpu_doorbell_index` stores logical assignments for KIQ, MEC rings, user queues, GFX rings, SDMA engines, MES, IH, VCN/UVD/VCE, VPE, non-CP ranges, max assignment, SDMA range, and XCC range.
- Enums describe layout constants for pre-Vega/CIK-style assignments, Vega20, Navi10, generic 64-bit doorbells, layout1, and SOC v1.0.
- Public functions are `amdgpu_mm_rdoorbell()`, `amdgpu_mm_wdoorbell()`, `amdgpu_mm_rdoorbell64()`, `amdgpu_mm_wdoorbell64()`, `amdgpu_doorbell_init()`, `amdgpu_doorbell_fini()`, `amdgpu_doorbell_create_kernel_doorbells()`, and `amdgpu_doorbell_index_on_bar()`.
- Convenience macros `RDOORBELL32`, `WDOORBELL32`, `RDOORBELL64`, and `WDOORBELL64` assume an in-scope `adev`.

## Control Flow
- ASIC setup initializes `adev->doorbell_index` elsewhere, then `amdgpu_doorbell_init()` uses those assignments and BAR size to determine how many kernel doorbells are available.
- `amdgpu_doorbell_create_kernel_doorbells()` allocates a doorbell-domain BO and maps it for CPU access.
- Rings and engine code use the index structure and read/write helpers to notify hardware through doorbells.
- Teardown calls `amdgpu_doorbell_fini()` to free the kernel doorbell BO and CPU mapping.

## Dependencies
- Requires AMDGPU core declarations, BO types, and PCI BAR information through the implementation.
- The assignment enums encode hardware ABI expectations for many ASIC generations and must align with engine programming.
- 64-bit doorbell paths use qword indexes while older layouts use dword indexing; comments document the unit differences.

## Integration Points
- Command submission rings, KIQ/KCQ, MEC, GFX, SDMA, MES, IH, VCN/UVD/VCE, VPE, and KFD share doorbell address space.
- `amdgpu_asic_init_doorbell_index()` populates the index layout before manager initialization.
- Doorbell BO GPU offsets are translated to absolute BAR indices by `amdgpu_doorbell_index_on_bar()`.

## Risks
- Doorbell index units differ by generation and doorbell width; mixing dword and qword assumptions can ring the wrong engine.
- Assignment ranges overlap intentionally for mutually exclusive multimedia blocks; new users must not allocate conflicting ranges.
- KFD can use the remainder of the BAR, so kernel reservation limits must stay accurate.
- Macros rely on an `adev` variable in scope, which can obscure dependencies in call sites.

## Test and Build Signals
- Build requires the implementation in `amdgpu_doorbell_mgr.c` and users to agree on prototypes and enum names.
- Runtime signals include successful doorbell BAR detection, nonzero kernel doorbell count, successful kernel doorbell BO allocation, and absence of out-of-aperture read/write errors.
- Engine tests should validate ring doorbells for compute, graphics, SDMA, IH, MES, and media blocks on each supported layout.
