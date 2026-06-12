# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/vf/vf_1.0/ia_css_vf.host.c

## Purpose
Implements host-side configuration for viewfinder decimation, including downscale selection, DMA setup, and binary parameter upload.

## Important APIs/Data Structures
`ia_css_vf_config()` fills `sh_css_isp_vf_isp_config` from `ia_css_vf_configuration`. `sh_css_vf_downscale_log2()` computes the log2 downscale. `ia_css_vf_configure()` connects a chosen `ia_css_binary`, output frame info, VF frame info, and `ia_css_configure_vf()`.

## Control Flow
The flow computes a downscale based on output and requested VF widths, clamps it to binary limits, writes it into a local configuration, binds DMA info, updates `vf_info->raw_bit_depth`, then asks the ISP config layer to apply it.

## Dependencies
Uses frame conversion helpers, DMA configuration, `ia_css_binary_max_vf_width()`, `ISP_VEC_NELEMS`, `min()`, and `atomisp_dev` warnings.

## Integration Points
Called from `ia_css_binary_fill_info()` when a binary needs VF output.

## Risks
Returns `-EINVAL` for null frame info, zero output width, indivisible DMA width ratios, or oversized VF input. A zero `ia_css_binary_max_vf_width()` can make downscale validation restrictive.

## Test/Build Signals
Build validates binary/frame APIs. Runtime should cover VF disabled, VF enabled, non-divisible DMA element widths, and max-width rejection.
