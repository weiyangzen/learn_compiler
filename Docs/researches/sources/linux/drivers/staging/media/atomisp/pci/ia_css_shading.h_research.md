# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_shading.h

## Purpose
This header exposes allocation helpers for CSS shading correction tables.

## Important APIs/Data Structures
The APIs are `ia_css_shading_table_alloc(width, height)` and `ia_css_shading_table_free(table)`. They operate on `struct ia_css_shading_table`, referenced from `ia_css_types.h` and ISP configuration.

## Control Flow
Callers allocate a table matching `ia_css_shading_info`, fill gains, assign it to `ia_css_isp_config.shading_table`, and free it only after CSS no longer references it.

## Dependencies
It includes `ia_css_types.h` for shading-related public types.

## Integration Points
Pipe info returns `ia_css_shading_info` so drivers can build tables. Pipe and stream ISP config APIs pass the shading table to firmware setup.

## Risks
The ISP config documentation says shading tables are pointer-copied, so caller lifetime is critical. Table dimensions must match the grid and Bayer scaling information or shading correction will be wrong.

## Test/Build Signals
Compile checks the declarations. Runtime signals are correct lens shading compensation and no memory faults when tables are enabled or replaced.
