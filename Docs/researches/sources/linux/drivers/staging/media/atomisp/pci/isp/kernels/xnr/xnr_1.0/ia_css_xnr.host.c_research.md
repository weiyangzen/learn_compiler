# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr.host.c

## Purpose
Implements host-side XNR1 default configuration, VAMEM table encoding, threshold encoding, and debug tracing.

## Important APIs/Data Structures
`default_xnr_config` sets threshold 6400. `ia_css_xnr_table_vamem_encode()` copies `ia_css_xnr_table.data` into `sh_css_isp_xnr_vamem_params`. `ia_css_xnr_encode()` converts public threshold into ISP YUV-bit precision. Debug functions are present but table tracing is a no-op.

## Control Flow
Encoding is direct: the table path performs a `memcpy`, while threshold encoding applies `uDIGIT_FITTING(from->threshold, 16, SH_CSS_ISP_YUV_BITS)` and stores a `uint16_t`.

## Dependencies
Uses CSS types, ISP bit-depth definitions, debug tracing, fixed-point helpers, and `ia_css_xnr.host.h`.

## Integration Points
Called by ISP parameter encoding for XNR1 and by table initialization/upload paths.

## Risks
The table copy assumes compatible layout and size. Threshold range is public `u0.16` but comments in the parameter header note an ISP-effective range tied to YUV bit depth.

## Test/Build Signals
Build catches type drift. Runtime should validate default threshold conversion and that VAMEM table uploads produce expected denoising behavior.
