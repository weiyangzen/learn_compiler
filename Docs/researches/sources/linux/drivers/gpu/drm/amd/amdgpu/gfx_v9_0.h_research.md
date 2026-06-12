# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.h

## Purpose

This header is the public declaration surface for the GFX 9.0 AMDGPU block used by nearby GFX implementations. It exposes the `gfx_v9_0_ip_block` descriptor and the `gfx_v9_0_select_se_sh()` helper for selecting shader-engine, shader-array, and instance addressing when programming graphics registers.

## Important APIs/Data Structures

- `extern const struct amdgpu_ip_block_version gfx_v9_0_ip_block`: declares the IP block descriptor consumed by AMDGPU device/IP discovery and initialization code.
- `void gfx_v9_0_select_se_sh(struct amdgpu_device *adev, u32 se_num, u32 sh_num, u32 instance, int xcc_id)`: declares a register-index selection helper. The parameters identify the target shader engine, shader array, per-block instance, and XCC instance.
- The header depends on externally visible types `struct amdgpu_device`, `struct amdgpu_ip_block_version`, and `u32`; those are not defined here and must be available through including translation units.

## Control Flow

There is no executable control flow in this header. Its only behavior is compile-time exposure of symbols guarded by `__GFX_V9_0_H__`.

## Dependencies

The file intentionally includes no other headers. It assumes consumers include the AMDGPU and kernel type definitions before or around this header. The declared selector is used by GFX code that needs to program indexed GRBM/GFX registers without duplicating register-index logic.

## Integration Points

- `gfx_v9_4_2.c` includes this header and calls `gfx_v9_0_select_se_sh()` from `gfx_v9_4_2_set_power_brake_sequence()` to broadcast the power-brake configuration across shader engines/shader arrays.
- The `gfx_v9_0_ip_block` declaration integrates with the wider AMDGPU IP block table, although this header itself does not register or initialize it.

## Risks

- Because the header does not include type definitions, include-order mistakes in consumers can produce compile failures.
- The selector API directly controls register targeting. Passing broadcast sentinel values or concrete indices incorrectly can route writes to the wrong shader engine, shader array, or instance.
- The `xcc_id` parameter makes the API suitable for multi-XCC devices, but callers that hard-code `0` may not affect all XCCs on partitioned hardware.

## Test/Build Signals

- A build signal is successful compilation of consumers that include this header, especially `gfx_v9_4_2.c`.
- Linkage must resolve `gfx_v9_0_ip_block` and `gfx_v9_0_select_se_sh()` from the corresponding implementation object.
- Runtime validation would come from register programming paths that call the selector and then confirm target-specific settings take effect.
