# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_param.h

## Purpose
This header defines ISP parameter layouts for BH DMEM coefficients and HMEM histogram storage.

## Important APIs/Data Structures
`struct sh_css_isp_bh_params` contains Y calculation coefficients `y_coef_r/g/b`. `struct sh_css_isp_bh_hmem_params` stores histogram planes as `u32 bh[ISP_HIST_COMPONENTS][IA_CSS_HMEM_BH_UNIT_SIZE]`.

## Control Flow
No implementation exists. Host encode writes DMEM coefficients; firmware writes HMEM histogram data for host decode.

## Dependencies
It includes `type_support.h`, conditionally `hmem.h`, and `ia_css_bh_types.h`.

## Integration Points
`ia_css_bh_encode()` fills DMEM params, while `ia_css_bh_hmem_decode()` reads the HMEM-compatible layout.

## Risks
The comment notes the HMEM struct "should be hmem_data_t" but cannot be for the pipe generator, so type substitution must remain layout-compatible. Histogram component sizes must match `hmem.h`.

## Test/Build Signals
Build validates HMEM macros unless `PIPE_GENERATION` excludes them. Runtime signals are correct histogram data length and coefficient programming.
