# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_mdss.h

## Purpose
`dpu_hw_mdss.h` is a shared type and constant header for DPU/MDSS hardware blocks. It centralizes block IDs, hardware enum spaces, blend masks, CSC dimensions, debug masks, format-layout metadata, color/CSC data structures, and tear-check/vsync structs.

## Important APIs/Data Structures
Important enums include `dpu_hw_blk_type`, `dpu_sspp`, `dpu_lm`, `dpu_stage`, `dpu_ctl`, `dpu_dsc`, `dpu_pingpong`, `dpu_merge_3d`, `dpu_intf`, `dpu_wb`, `dpu_cwb`, `dpu_wd_timer`, and `dpu_3d_blend_mode`. `struct dpu_hw_fmt_layout` describes framebuffer plane addresses, pitches, sizes, and dimensions. `struct dpu_csc_cfg` carries CSC matrix, bias, and clamp values. `struct dpu_hw_tear_check` and `struct dpu_hw_pp_vsync_info` provide command-mode timing data.

## Control Flow
This header contains no executable flow. It shapes control flow elsewhere by providing enum ranges and sentinel values used in loops, array sizing, resource tracking, and versioned register wrappers.

## Dependencies
It includes Linux kernel helpers, error definitions, `msm_drv.h`, and `disp/mdp_format.h`. Many DPU hardware wrapper headers depend on it for consistent enum values and common structs.

## Integration Points
The file is the common vocabulary between KMS, resource manager, planes, encoders, pingpong, layer mixer, writeback, VBIF, and top-level MDP wrappers. Register wrappers use its debug masks to control DPU register logging.

## Risks
Enum numeric values often map directly to array indexes or hardware programming assumptions. Changing them can break resource tracking or register encodings. The blend masks and limits are used across composition logic, so incompatible changes can affect alpha behavior and stage allocation.

## Test/Build Signals
Build signals are broad because almost every listed file includes this header directly or indirectly. Runtime validation comes from successful resource allocation across all block types, correct debug logging masks, valid framebuffer layout handling, and command-mode TE/vsync programming.
