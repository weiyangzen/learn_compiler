# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_param.h

## Purpose
Defines ISP-facing XNR1 scalar and VAMEM table parameter layouts.

## Important APIs/Data Structures
`SH_CSS_ISP_XNR_TABLE_SIZE` maps to VAMEM2 table size outside pipe generation. `struct sh_css_isp_xnr_vamem_params` contains the table array. `struct sh_css_isp_xnr_params` contains a `u16 threshold`.

## Control Flow
No executable flow. Host encoders fill these structures for firmware consumption.

## Dependencies
Includes `type_support.h` and `system_global.h`, relying on VAMEM table-size constants.

## Integration Points
Used by `ia_css_xnr_table_vamem_encode()` and `ia_css_xnr_encode()`.

## Risks
`PIPE_GENERATION` changes table size to zero, so build context affects the structure layout. Threshold comments note a public range wider than practical ISP range.

## Test/Build Signals
Compile in normal and pipe-generation contexts should be checked. Runtime table upload should confirm the expected 64-entry VAMEM2 size.
