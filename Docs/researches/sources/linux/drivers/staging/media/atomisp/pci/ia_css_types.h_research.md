# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_types.h

## Purpose
This central public type header defines shared CSS data structures for resolutions, buffers, shading, grids, morphing, digital zoom, capture, and ISP filter configuration.

## Important APIs/Data Structures
Important definitions include CSS API version macros, `ia_css_ptr`, `struct ia_css_resolution`, `coordinate`, `vector`, `data`, `host_data`, `isp_data`, `ia_css_shading_info`, `ia_css_grid_info`, `ia_css_morph_table`, `ia_css_dvs_6axis_config`, `ia_css_dz_config`, `enum ia_css_capture_mode`, `struct ia_css_capture_config`, and the large pointer-based `struct ia_css_isp_config`.

## Control Flow
The header has no execution. It provides the data contract copied or referenced by stream/pipe configuration, parameter setters, and kernel encoders.

## Dependencies
It includes `type_support.h`, `ia_css_frac.h`, and many ISP kernel type headers for AA, ANR, CNR, CSC, CTC, DP, DE, FC, FPN, GC, MACC, OB, S3A, SC, SDIS, TNR, WB, XNR, YNR, and output.

## Integration Points
Nearly every CSS public header depends on this file. `ia_css_isp_params.c` copies values from `ia_css_isp_config` into `ia_css_isp_parameters`, and pipe info returns grid/shading data defined here.

## Risks
Because `ia_css_isp_config` holds many pointers, ownership and lifetime are critical; comments call out shading and morph tables as pointer-copied. Any type change can ripple through firmware ABI, driver allocation, and generated parameter code.

## Test/Build Signals
Build coverage is broad because this header fans into most CSS code. Runtime validation comes from all ISP configuration blocks applying correctly and from grid/shading/digital-zoom metadata matching driver expectations.
