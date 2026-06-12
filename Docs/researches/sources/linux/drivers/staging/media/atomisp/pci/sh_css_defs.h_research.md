# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_defs.h

## Purpose
`sh_css_defs.h` centralizes host/ISP preprocessor constants and sizing formulas for the AtomISP CSS pipeline. It defines numeric limits, fixed-point shifts, grid dimensions, Bayer downscale factor identifiers, shading/morph/statistics table dimensions, and internal frame width/height calculations that must be shared with firmware-side code.

## Important APIs/Data Structures
This file exports macros rather than functions or structs. Important groups are `SH_CSS_*` precision constants, `SH_CSS_BDS_FACTOR_*` plus `PACK_BDS_FACTOR()`, maximum sensor/viewfinder/grid dimensions, `_ISP_*` table-dimension helpers, `ISP_BQ_GRID_WIDTH()`/`ISP_BQ_GRID_HEIGHT()`, `ISP_S3ATBL_*` statistics layout helpers, and `__ISP_INTERNAL_WIDTH()`/`__ISP_INTERNAL_HEIGHT()` for internal pipe geometry.

## Control Flow
There is no runtime control flow. Compile-time selection is used for `SH_CSS_MAX_CONTINUOUS_SENSOR_WIDTH/HEIGHT` based on `ISP_VMEM_DEPTH`, and many formulas expand differently depending on caller-supplied pipeline flags such as downscaling, cropping, raw binning, continuous mode, DVS envelope, number of chunks, and ISP pipe mode.

## Dependencies
The header includes `<linux/math.h>` and `"isp.h"`, relying on macros such as `DIV_ROUND_UP`, `CEIL_MUL`, `BIT`, `ISP_VEC_NELEMS`, `ISP_VMEM_DEPTH`, and `HIVE_ISP_DDR_WORD_BYTES`. Comments note that `vamem.h` is intentionally not included because this header is visible to ISP/pipeline-generator contexts.

## Integration Points
The formulas feed parameter generation, shading-table sizing, morph-table allocation, MIPI padding assumptions, binary selection, 3A statistics allocation, and DVS/cropping calculations in the CSS host code. The constants also act as ABI assumptions with firmware binaries because some are used in preprocessor expressions, so changing them changes the host/firmware contract.

## Risks
The macros perform arithmetic without type safety and rely on caller-provided values being valid and nonzero where division occurs. Geometry and alignment formulas are tightly coupled to ISP vector width and DDR word width, so a change in `isp.h` can ripple through table sizes. Comments explicitly state the internal-width rules are complicated and under-explained, which raises regression risk for scaling/cropping work.

## Test/Build Signals
Build coverage is mainly through compilation of all users of the macros. Useful validation signals are successful AtomISP builds across ISP2400/ISP2401 configurations and runtime paths that allocate shading, morph, 3A, and DVS buffers without size mismatches. There are no local self-tests in this header.
