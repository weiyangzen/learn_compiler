# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dsc_1_2.c

## Purpose
`dpu_hw_dsc_1_2.c` implements the DSC v1.2 hardware wrapper. It handles newer encoder/control sub-block layouts, native 4:2:2/4:2:0 flags, packed threshold registers, and DSC-to-pingpong mux binding through catalog sub-block offsets.

## Important APIs/Data Structures
The exported API is `dpu_hw_dsc_init_1_2()`. Internal functions include `_dsc_calc_output_buf_max_addr()`, `dpu_hw_dsc_disable_1_2()`, `dpu_hw_dsc_config_1_2()`, `dpu_hw_dsc_config_thresh_1_2()`, `dpu_hw_dsc_bind_pingpong_blk_1_2()`, and `_setup_dcs_ops_1_2()`. It consumes `struct drm_dsc_config` and `struct dpu_dsc_sub_blks`.

## Control Flow
Configuration writes common split/multiplex state, derives active slices per encoder, programs data-flow control including initial lines and output buffer limit, then writes DSC main config, picture/slice sizes, chunk size, HRD delays, scale intervals, offsets, flatness, RC model/config, and wrapper enable flags. Threshold programming packs multiple table values into each register. Disable clears wrapper and encoder controls. Bind writes the pingpong mux to the DSC CTL sub-block.

## Dependencies
The file depends on DRM DSC helpers, DPU catalog DSC sub-block definitions, register I/O, DRM managed allocation, and DSC feature bits such as `DPU_DSC_NATIVE_42x_EN`.

## Integration Points
Resource or encoder setup selects this initializer for v1.2 hardware. The resulting ops are used through the same `dpu_hw_dsc` abstraction as the legacy wrapper, so encoder DSC setup and CTL flush handling remain common.

## Risks
`_dsc_calc_output_buf_max_addr()` uses a fixed 2400 value and divides by slice count, with further halving for native 42x support; invalid slice counts would be dangerous if not validated upstream. Native 420/422 doubles programmed bpp per hardware requirement, so mode flags must match DSC config. Many fields are packed into shared registers, making off-by-shift errors high impact.

## Test/Build Signals
Build validates v1.2 register constants and DSC config fields. Runtime signals include successful DSC 1.2 panels, correct native 420/422 behavior when supported, no corrupted compressed output, and stable reconfiguration through disable/config cycles.
