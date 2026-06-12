# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr.host.h

## Purpose
Declares the host interface for XNR1 parameter and VAMEM-table encoding.

## Important APIs/Data Structures
Exports `default_xnr_config`, `ia_css_xnr_table_vamem_encode()`, `ia_css_xnr_encode()`, `ia_css_xnr_table_debug_dtrace()`, and `ia_css_xnr_debug_dtrace()`.

## Control Flow
No executable flow. The API separates scalar XNR threshold encoding from division lookup-table encoding.

## Dependencies
Includes `sh_css_params.h`, `ia_css_xnr_param.h`, and `ia_css_xnr_table.host.h`.

## Integration Points
Used by ISP parameter setup for XNR-enabled binaries and by VAMEM table configuration.

## Risks
The table and scalar APIs must be called with matching XNR generation and VAMEM type.

## Test/Build Signals
Compile validates declarations. Parameter tests should ensure both scalar and table encoders link into XNR1 builds.
