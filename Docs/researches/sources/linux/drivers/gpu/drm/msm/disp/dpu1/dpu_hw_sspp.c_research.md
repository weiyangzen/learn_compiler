# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp.c

## Purpose
`dpu_hw_sspp.c` implements the pre-v13 DPU source surface processing pipe hardware wrapper. It programs source format, rectangles, addresses, strides, multirect, pixel extension, scaler, CSC, solid fill, QoS LUT/control, CDP, debugfs, and clock-force control.

## Important APIs/Data Structures
The exported constructor is `dpu_hw_sspp_init()`. Shared helper APIs include `dpu_hw_setup_multirect_impl()`, `dpu_hw_setup_format_impl()`, `dpu_hw_setup_solidfill_impl()`, `dpu_hw_sspp_setup_qos_ctrl_impl()`, `dpu_hw_sspp_setup_opmode()`, `dpu_hw_sspp_setup_csc10_opmode()`, `dpu_hw_sspp_setup_scaler3()`, and `dpu_hw_sspp_setup_csc()`. The central object is `struct dpu_hw_sspp`, with behavior exposed through `struct dpu_hw_sspp_ops`.

## Control Flow
Initialization validates MMIO, allocates an SSPP wrapper, stores UBWC data and MDSS version, then dispatches either v13 initialization or pre-v13 `_setup_layer_ops()`. Format setup selects register offsets based on multirect index, programs UBWC fetch/config when needed, encodes pixel format and unpack pattern, updates CSC opmode for YUV, writes registers, and clears UBWC errors. Address setup splits address/stride programming between solo, rect0, and rect1 modes.

## Dependencies
The file depends on DRM debugfs, DPU catalog and layer mixer headers, `dpu_formats.h`, `dpu_kms.h`, Qualcomm UBWC data, and shared register/scaler/CSC/CDP helpers in `dpu_hw_util.c`.

## Integration Points
`dpu_plane.c` calls the SSPP ops during plane atomic update. `dpu_kms.c` and debugfs setup expose SSPP register dumps. Resource manager creates and hands out SSPP objects during plane assignment.

## Risks
UBWC programming depends on valid `qcom_ubwc_cfg_data`; unsupported versions warn and program zero control. Multirect address/stride sharing is subtle and can corrupt scanout if rect indexes are wrong. The pixel extension setup writes `lr_pe[3]` to the C3 TB register, which is behavior worth regression watching.

## Test/Build Signals
Build signals include successful compilation with UBWC and debugfs options. Runtime signals include correct linear/UBWC scanout, YUV CSC, multirect planes, solid fill, QoS programming, and clean UBWC error status after format setup.
