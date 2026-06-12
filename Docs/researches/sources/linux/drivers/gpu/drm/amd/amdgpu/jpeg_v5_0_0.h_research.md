# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.h

## Purpose
This header defines SOC24-style JPEG v5.0.0 DPG SRAM register offsets and exposes the JPEG v5.0.0 IP block descriptor.

## Important APIs/Data Structures
- `vcnipJPEG_CGC_GATE`, `vcnipJPEG_CGC_CTRL`, `vcnipJPEG_SYS_INT_EN`, `vcnipUVD_NO_OP`, and `vcnipJPEG_DEC_GFX10_ADDR_CONFIG` are internal offsets used for direct or indirect JPEG DPG programming.
- `jpeg_v5_0_0_ip_block` is the exported IP descriptor for JPEG major 5 minor 0 revision 0.

## Control Flow
The header has no runtime logic. Its constants are consumed by DPG helper functions in `jpeg_v5_0_0.c` to build direct register writes or PSP SRAM command entries.

## Dependencies
The descriptor declaration depends on amdgpu IP block type definitions supplied by including code. The DPG constants are hardware register offsets understood by SOC24 JPEG DPG write macros.

## Integration Points
The companion `.c` file uses these constants in `jpeg_engine_5_0_0_dpg_clock_gating_mode()` and `jpeg_v5_0_0_start_dpg_mode()`. The descriptor integrates with amdgpu ASIC IP discovery.

## Risks
The constants are raw offsets; incorrect values would break DPG startup without affecting non-DPG paths. Since v5.0.0 also reuses v4.0.3 command emitters, these constants only cover DPG programming and not the entire ring packet contract.

## Test/Build Signals
Build success confirms the descriptor is defined and DPG constants are visible. Runtime signals include successful JPEG DPG startup in direct and indirect SRAM modes and normal IP block registration for JPEG v5.0.0.
