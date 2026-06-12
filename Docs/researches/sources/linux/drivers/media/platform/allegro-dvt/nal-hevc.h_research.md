# Research: sources/linux/drivers/media/platform/allegro-dvt/nal-hevc.h

## Purpose
This header defines C representations of selected HEVC VPS, SPS, PPS, VUI, HRD, and profile-tier-level syntax. It also provides V4L2-to-HEVC metadata mapping helpers and declarations for reading/writing HEVC NAL units.

## Important APIs/Data Structures
Major structures include `nal_hevc_profile_tier_level`, `nal_hevc_vps`, `nal_hevc_hrd_parameters`, `nal_hevc_vui_parameters`, `nal_hevc_sps`, and `nal_hevc_pps`. Inline helpers include `nal_hevc_profile()`, `nal_hevc_tier()`, `nal_hevc_level()`, `nal_hevc_full_range()`, `nal_hevc_color_primaries()`, `nal_hevc_transfer_characteristics()`, and `nal_hevc_matrix_coeffs()`. Public declarations cover `nal_hevc_write_vps/read_vps`, `write_sps/read_sps`, `write_pps/read_pps`, and `write_filler/read_filler`.

## Control Flow
Callers map V4L2 controls and format state into HEVC syntax structures, then call write APIs to emit start-code-prefixed RBSP NAL units. Read APIs parse matching bitstreams back into the same structures, subject to the limited syntax supported by the implementation.

## Dependencies
The header depends on Linux errno/types, V4L2 controls, and videodev2 color/pixel enums. Its implementation uses `nal-rbsp.h`.

## Integration Points
`allegro-core.c` uses this header for HEVC VPS/SPS/PPS/filler generation. HEVC profile, level, tier, colorspace, transfer, matrix, timing, HRD, tile, and loop-filter metadata flow from channel controls and firmware encode responses into these structures.

## Risks
Several arrays are intentionally small, including HRD parameter sets, tile dimensions, and sub-layer arrays. Unsupported HEVC features such as scaling lists, reference picture sets, long-term references, and extensions are marked unsupported in the implementation. The level helper returns scaled `general_level_idc`, so callers must pass V4L2 HEVC level enums, not raw level values.

## Test/Build Signals
Build signals include successful compilation of `nal-hevc.c` with `allegro-core.c`. Runtime signals include successful HEVC IDR frames with VPS/SPS/PPS emitted before VCL data and successful filler generation for stream padding.
