# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.h

## Purpose
This header declares the JPEG v5.3.0 IP block and defines the compact set of VCN IP-relative register constants needed for JPEG DPG SRAM programming.

## Important APIs/data structures
The external symbol is `jpeg_v5_3_0_ip_block`. The defined constants are `vcnipJPEG_CGC_GATE`, `vcnipJPEG_CGC_CTRL`, `vcnipJPEG_SYS_INT_EN`, `vcnipUVD_NO_OP`, and `vcnipJPEG_DEC_GFX10_ADDR_CONFIG`. These are not normal SOC15 register offsets; they are used by DPG helper macros that write JPEG programming sequences directly or through SRAM.

## Control flow
There is no control flow. The constants are consumed by `jpeg_engine_5_0_0_dpg_clock_gating_mode` and `jpeg_v5_3_0_start_dpg_mode` to populate dynamic-power-gating state and program tiling and interrupt enable registers.

## Dependencies
The header depends on consumers already having AMDGPU IP block declarations available. It is paired with VCN 5.3.0 generated register headers in the C implementation.

## Integration points
The IP block declaration integrates with AMDGPU IP initialization. The DPG constants integrate with SOC24 JPEG DPG macros and PSP SRAM update flow.

## Risks
The closing comment says `__JPEG_V5_0_0_H__` even though the guard is `__JPEG_V5_3_0_H__`; this is cosmetic but can mislead copy-forward reviews. Incorrect DPG offsets would affect power-gated startup in ways normal ring tests may not catch because the DPG path skips ring testing.

## Test/build signals
Compilation of `jpeg_v5_3_0.c` confirms symbol availability. Runtime confidence comes from successful DPG start, PSP SRAM update, and decode submission on systems with JPEG DPG enabled.
