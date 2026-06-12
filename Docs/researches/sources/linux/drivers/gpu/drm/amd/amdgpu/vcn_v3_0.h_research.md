# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v3_0.h

## Purpose

This header is the public declaration point for the AMDGPU VCN 3.0 IP block implementation. It allows other AMDGPU compilation units to reference the VCN 3.0 `amdgpu_ip_block_version` without exposing the implementation details from `vcn_v3_0.c`.

## Important APIs/data structures

- `extern const struct amdgpu_ip_block_version vcn_v3_0_ip_block;` is the only exported symbol.
- The include guard `__VCN_V3_0_H__` prevents repeated inclusion.
- The referenced `struct amdgpu_ip_block_version` is the AMDGPU IP-block descriptor type used by the driver IP discovery and initialization framework.

## Control flow

The header itself contains no executable control flow. At compile time, including this header makes `vcn_v3_0_ip_block` visible to whichever AMDGPU code selects and registers VCN 3.0 support. At runtime, users of that symbol reach the lifecycle callbacks defined in `vcn_v3_0.c` through the descriptor's `funcs` field.

## Dependencies

The header assumes `struct amdgpu_ip_block_version` has been declared before use or is visible through surrounding include order. It does not include another local header itself and therefore relies on the including translation unit to provide the necessary type context.

## Integration points

- Integrates VCN 3.0 with AMDGPU's IP block registration/discovery path through the exported descriptor.
- Keeps the C implementation private: ring functions, interrupt handlers, firmware setup helpers, and power-management routines remain file-local in `vcn_v3_0.c`.

## Risks

- Because this header exports only the IP block descriptor, any additional cross-file helper added in `vcn_v3_0.c` would require an explicit declaration here or in another shared header.
- The lack of direct includes keeps this header lightweight but makes it sensitive to include-order assumptions for the descriptor type.

## Test/build signals

- A successful AMDGPU build that references `vcn_v3_0_ip_block` confirms the declaration matches the definition in `vcn_v3_0.c`.
- Link failures involving `vcn_v3_0_ip_block` would indicate the implementation object was not built or the declaration/definition names diverged.
