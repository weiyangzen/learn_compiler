# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.h

## Purpose
`dpu_hw_cdm.h` declares the chroma down module configuration and hardware wrapper API. It defines how callers specify CDM output dimensions, bit depth, downsampling, CSC, output target, and pingpong source.

## Important APIs/Data Structures
`struct dpu_hw_cdm_cfg` is the central configuration record with output size, bit depth, horizontal/vertical downsample type, output format, CSC config, output type, and pingpong id. Enums define downsample type, output target (`HDMI` or `WB`), output bit depth, and hardware opmode methods. `struct dpu_hw_cdm_ops` exposes `enable()` and `bind_pingpong_blk()`. `struct dpu_hw_cdm` stores the register map, catalog caps, id, and ops.

## Control Flow
There is no executable flow except `to_dpu_hw_cdm()`. Runtime behavior is provided by `dpu_hw_cdm.c`, where callers initialize a CDM object and call the ops after clocks are enabled.

## Dependencies
The header depends on DPU MDSS and top-level hardware definitions, `struct msm_format`, `struct dpu_csc_cfg`, `enum dpu_pingpong`, and catalog `struct dpu_cdm_cfg` definitions.

## Integration Points
Physical encoder helpers store a `dpu_hw_cdm_cfg` in `struct dpu_encoder_phys` and pass it to CDM ops. Writeback and video encoders use CDM for YUV output conversion/downsampling. CTL and mux configuration reference the CDM id for active path and flush programming.

## Risks
The config fields are low-level hardware values; invalid enum combinations can fail or program unsupported downsampling. The header does not enforce YUV-only use or bit-depth compatibility, leaving validation to the implementation and callers.

## Test/Build Signals
Compilation checks that all CDM users agree on config and ops types. Runtime validation comes from successful CDM initialization, YUV output correctness, and absence of CDM enable or flush failures in encoder paths.
