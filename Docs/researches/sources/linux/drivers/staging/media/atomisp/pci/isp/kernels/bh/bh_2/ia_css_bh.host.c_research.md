# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh.host.c

## Purpose
This file implements host encode/decode helpers for the Bayer Histogram/3A histogram kernel.

## Important APIs/Data Structures
`ia_css_bh_hmem_decode()` converts `struct ia_css_bh_table` HMEM data to `struct ia_css_3a_rgby_output`. `ia_css_bh_encode()` maps `struct ia_css_3a_config` AE Y coefficients into `struct sh_css_isp_bh_params`.

## Control Flow
Decode returns early on NULL HMEM, asserts HMEM size, then deinterleaves R/G/B/Y histogram planes by index. Encode applies `uDIGIT_FITTING()` to R/G/B AE coefficients with `SH_CSS_AE_YCOEF_SHIFT`.

## Dependencies
It includes `ia_css_types.h`, `sh_css_internal.h`, `assert_support.h`, `sh_css_frac.h`, and `ia_css_bh.host.h`.

## Integration Points
Generated parameter processing calls `ia_css_bh_encode()` for BH DMEM parameters. 3A statistics retrieval paths decode BH HMEM output into host RGBY statistics.

## Risks
The HMEM size assert ties this code to hardware histogram depth. Decode assumes `out_ptr` is valid and large enough. Coefficient fitting can clamp/truncate values, affecting AE luminance calculation.

## Test/Build Signals
Build validates HMEM and S3A type dependencies. Runtime signals include valid 3A histogram output and AE Y coefficients reflected in firmware.
