# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/ynr/ynr_1.0/ia_css_ynr_param.h

## Purpose
Defines ISP-facing parameter layouts for YNR1 and YEE1.

## Important APIs/Data Structures
`struct sh_css_isp_ynr_params` contains threshold and gain fields for luma/chroma noise reduction. `struct sh_css_isp_yee_params` contains direction thresholds, detail gain, coring, positive/negative scale and clip values, and `Yclip`.

## Control Flow
No executable code. Host encoders populate these structs from public NR and EE configs.

## Dependencies
Includes `type_support.h` for `s32`.

## Integration Points
Used by `ia_css_nr_encode()`, `ia_css_yee_encode()`, and debug dump functions.

## Risks
The field list mirrors firmware ABI; ordering and signedness must not drift. Some fields are derived constants rather than directly configurable public inputs.

## Test/Build Signals
Compile validates type layout. Dump output can be used to confirm full parameter population.
