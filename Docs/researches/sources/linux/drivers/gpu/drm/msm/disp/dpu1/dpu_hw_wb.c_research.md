# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.c

## Purpose
`dpu_hw_wb.c` implements the writeback block hardware wrapper. It programs destination addresses, output format, ROI, QoS LUTs, CDP, pingpong binding, and writeback clock-force control.

## Important APIs/Data Structures
The exported constructor is `dpu_hw_wb_init()`. Ops include `setup_outaddress`, `setup_outformat`, optional `setup_roi`, optional `setup_qos_lut`, optional `setup_cdp`, optional `bind_pingpong_blk`, and optional `setup_clk_force_ctrl`. `struct dpu_hw_wb_cfg` provides destination layout and ROI information.

## Control Flow
Initialization validates MMIO, allocates the wrapper, assigns `addr + cfg->base`, stores catalog caps, and fills ops based on feature bits and MDSS major version. Format setup encodes chroma sampling, fetch type, bits per component, alpha behavior, unpack pattern, strides, and output size. ROI setup writes image size and output rectangle. Pingpong binding maps normal pingpong IDs or CWB pingpong IDs into `WB_MUX`.

## Dependencies
The file depends on DRM-managed allocation, DPU catalog/MDSS/HWIO definitions, DPU format helpers, `dpu_hw_util.c` QoS/CDP/clock helpers, and KMS logging.

## Integration Points
KMS initializes writeback display support when catalog WB resources exist. DPU writeback and encoder paths call these ops to program writeback jobs and bind output topology. QoS/CDP behavior aligns writeback with plane memory behavior.

## Risks
The file defines `WB_DST_YSTRIDE1` twice, harmless but noisy. UBWC destination programming is minimal in the visible code; if compressed writeback formats are added, more control bits may be needed. Pingpong mux values for CWB are hard-coded and topology-sensitive.

## Test/Build Signals
Build signals include writeback support compiling against DRM writeback and DPU format APIs. Runtime signals include valid writeback framebuffer output, correct ROI cropping, pingpong/CWB muxing, QoS programming, and clock force behavior on v9+ cores.
