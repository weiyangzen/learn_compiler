# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/xnr/xnr_1.0/ia_css_xnr_types.h

## Purpose
Declares public XNR1 configuration and table types.

## Important APIs/Data Structures
Defines VAMEM1 and VAMEM2 XNR table sizes as 64 entries. `union ia_css_xnr_data` stores either VAMEM table shape, `struct ia_css_xnr_table` tags the table with `enum ia_css_vamem_type`, and `struct ia_css_xnr_config` exposes a `u16 threshold`.

## Control Flow
No executable flow. These types are configured by API users or defaults and encoded later.

## Dependencies
Relies on `BIT`, `u16`, and `enum ia_css_vamem_type` from the wider CSS type environment.

## Integration Points
Used by XNR table initialization and scalar/table encoders.

## Risks
VAMEM type must match the active ISP generation. A table with the wrong union member or threshold scale will produce incorrect denoising.

## Test/Build Signals
Compile validates CSS type availability. Runtime should verify default table and threshold behavior on VAMEM2 paths.
