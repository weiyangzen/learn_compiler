# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf_types.h

## Purpose
Declares the host/API configuration object for viewfinder decimation.

## Important APIs/Data Structures
`struct ia_css_vf_configuration` contains `vf_downscale_bits` and a pointer to `const struct ia_css_frame_info info`. The frame pointer determines whether VF output is enabled and provides dimensions/format for DMA setup.

## Control Flow
No executable flow. The object is filled by `ia_css_vf_configure()` and encoded into `sh_css_isp_vf_isp_config`.

## Dependencies
Includes public frame metadata and CSS type support.

## Integration Points
Connects binary dimension selection with ISP VF parameter upload.

## Risks
The `info` pointer is nullable by design; callers and encoders must preserve the distinction between disabled VF and enabled VF with valid frame info.

## Test/Build Signals
Compile checks type availability. Runtime should verify VF-disabled paths and valid VF frame info paths.
