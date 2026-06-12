# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v4_0.h

## Purpose

This header declares the public interface for the AMDGPU VCN 4.0 implementation. It exposes the IP block descriptor and the VCN 4.0 RAS sub-block enumeration used by poison-status handling.

## Important APIs/data structures

- `enum amdgpu_vcn_v4_0_sub_block` currently defines `AMDGPU_VCN_V4_0_VCPU_VCODEC` and `AMDGPU_VCN_V4_0_MAX_SUB_BLOCK`.
- `extern const struct amdgpu_ip_block_version vcn_v4_0_ip_block;` exports the VCN 4.0 IP descriptor implemented in `vcn_v4_0.c`.
- The include guard is `__VCN_V4_0_H__`.

## Control flow

The header has no runtime control flow. It provides constants and declarations used by compilation units that need to register or reason about the VCN 4.0 block. At runtime, `vcn_v4_0_ip_block` leads to the callback table defined in `vcn_v4_0.c`, and the enum bounds RAS poison-status iteration over VCN sub-blocks.

## Dependencies

The header relies on external visibility of `struct amdgpu_ip_block_version` from the including context. The enum is self-contained and does not require other declarations.

## Integration points

- The IP descriptor declaration integrates this generation into AMDGPU's IP block selection and lifecycle code.
- The sub-block enum integrates with `vcn_v4_0_query_poison_by_instance()` and `vcn_v4_0_query_ras_poison_status()` in the C file.

## Risks

- Adding new VCN RAS sub-blocks requires updating this enum and the matching switch logic in `vcn_v4_0.c`; otherwise poison-status iteration will ignore the new block.
- The header intentionally does not expose ring helpers or lifecycle functions, so any future cross-file helper use requires a deliberate API expansion.

## Test/build signals

- Build success confirms users can resolve `vcn_v4_0_ip_block` and enum names.
- RAS poison query coverage should indirectly exercise the enum's `MAX_SUB_BLOCK` bound.
