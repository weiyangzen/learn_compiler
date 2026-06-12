# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/uds/uds_1.0/ia_css_uds_param.h

## Purpose
Defines host and SP parameter containers for the UDS up/down-scaling kernel.

## Important APIs/Data Structures
`struct ia_css_uds_config` and `struct sh_css_sp_uds_params` both contain `struct sh_css_crop_pos crop_pos` and `struct sh_css_uds_info uds`. The duplication separates API-side configuration from SP-side parameter transport while preserving identical field content.

## Control Flow
No executable code. Callers fill crop position and UDS coefficients; SP/ISP configuration code consumes the values.

## Dependencies
Includes `sh_css_uds.h` for crop and scaler information structures.

## Integration Points
Used by scaling-capable binaries and digital zoom or fractional downscale paths that configure crop plus UDS ratios.

## Risks
Because the two structures mirror each other, layout drift between host and SP expectations is the main risk. Incorrect crop/scaler values can produce shifted or resized output.

## Test/Build Signals
Compile validates `sh_css_uds` type definitions. Runtime tests should verify resize, crop, and digital zoom output dimensions.
