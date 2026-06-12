# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.c

## Purpose
`dpu_hw_cdm.c` implements the chroma down module hardware wrapper. It programs CSC, chroma downsampling coefficients and modes, output size, packer mode, and pingpong/CDM mux binding for YUV outputs to HDMI-like interfaces or writeback.

## Important APIs/Data Structures
The key exported API is `dpu_hw_cdm_init()`, which returns a `struct dpu_hw_cdm` with `enable` and, on DPU 5+, `bind_pingpong_blk` ops. Internal routines are `dpu_hw_cdm_setup_cdwn()`, `dpu_hw_cdm_enable()`, and `dpu_hw_cdm_bind_pingpong_blk()`. Static coefficient arrays define cosite/offsite horizontal and vertical filters.

## Control Flow
`dpu_hw_cdm_enable()` validates context/config and requires a YUV output format. It programs CSC through `dpu_hw_csc_setup()`, configures downsampling based on horizontal and vertical types, sets HDMI packer mode for HDMI output, binds the pingpong source when supported, then enables CSC and packer registers. `dpu_hw_cdm_setup_cdwn()` builds the downsample opmode from enum values, writes filter coefficients where needed, sets output size and clamp, and returns errors for unsupported types.

## Dependencies
The file depends on bitfield helpers, DRM managed allocation, DPU register utilities, catalog CDM entries, MDSS format macros, DPU CSC setup helpers, DPU KMS/debug definitions, and MDSS version data for generation-specific ops.

## Integration Points
Encoder helpers configure CDM for video YUV or writeback paths, passing `dpu_hw_cdm_cfg` from `dpu_encoder_phys`. CTL flush code has CDM flush bits, and INTF/WB topology references the CDM id through `dpu_hw_intf_cfg`. Pingpong binding connects the pixel source to the CDM mux.

## Risks
Non-YUV formats return `-EINVAL`, so callers must gate CDM setup to YUV output needs. HDMI output rejects `CHROMA_H1V2`. The mux programming uses special values for CWB and disabled states; wrong pingpong ids can route pixels incorrectly. Coefficients are hard-coded and must match hardware expectations.

## Test/Build Signals
Build validates register constants and op signatures. Runtime signals include successful YUV writeback or HDMI/DP YUV output, no CDM enable errors for supported formats, correct chroma sampling, and visible color correctness after CSC/downsample.
