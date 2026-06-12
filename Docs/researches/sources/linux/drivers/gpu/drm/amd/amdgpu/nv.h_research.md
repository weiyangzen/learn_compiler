# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nv.h

## Purpose

This header exposes the NV common IP block and a small set of NV-specific helper entry points used by AMDGPU code outside `nv.c`.

## Important APIs/Data Structures

- `extern const struct amdgpu_ip_block_version nv_common_ip_block`
- `void nv_grbm_select(struct amdgpu_device *adev, u32 me, u32 pipe, u32 queue, u32 vmid)`
- `void nv_set_virt_ops(struct amdgpu_device *adev)`
- `int cyan_skillfish_reg_base_init(struct amdgpu_device *adev)`
- Include guard `__NV_H__`

## Control Flow

The header has no runtime control flow. It declares functions and the common IP block so other AMDGPU translation units can call or register them.

## Dependencies

- Includes `nbio_v2_3.h`, which also brings in SOC15 common declarations needed by the NV common setup path.
- Depends on the implementation of `nv_common_ip_block`, `nv_grbm_select`, and `nv_set_virt_ops` in `nv.c`; `cyan_skillfish_reg_base_init` is declared for an implementation outside the listed source file.

## Integration Points

- The device IP discovery/ASIC setup path can include this header to add `nv_common_ip_block`.
- GFX code can use `nv_grbm_select` to select ME/pipe/queue/VMID through GRBM controls.
- SR-IOV setup can use `nv_set_virt_ops` to install NV virtualization operations.
- Cyan Skillfish setup can call `cyan_skillfish_reg_base_init` for register base initialization.

## Risks

- `cyan_skillfish_reg_base_init` is declared but not defined in the listed files, so its linkage depends on another build unit.
- Including `nbio_v2_3.h` from the public NV header may pull a specific NBIO version declaration into users that only need NV prototypes.
- Consumers need a visible `struct amdgpu_device` declaration from the broader include graph.

## Test/Build Signals

- Link tests should resolve `nv_common_ip_block`, `nv_grbm_select`, `nv_set_virt_ops`, and the external Cyan Skillfish function.
- Compile tests should confirm this header can be included by NV setup code without missing AMDGPU type declarations.
