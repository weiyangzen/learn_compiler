# Research: sources/linux/drivers/staging/media/atomisp/pci/isp/kernels/bh/bh_2/ia_css_bh_types.h

## Purpose
This type header defines Bayer Histogram table sizes, color plane IDs, and host table layout.

## Important APIs/Data Structures
It defines `IA_CSS_HMEM_BH_TABLE_SIZE`, `IA_CSS_HMEM_BH_UNIT_SIZE`, color indexes `BH_COLOR_R/G/B/Y`, and `struct ia_css_bh_table`.

## Control Flow
No code executes. Decode helpers and statistics consumers use the color indexes and table shape.

## Dependencies
It assumes `ISP_HIST_DEPTH` and `ISP_HIST_COMPONENTS` are available from included HMEM/statistics context.

## Integration Points
BH HMEM decode and 3A statistics paths use this table to expose RGBY histogram results.

## Risks
The header relies on external macros without including their provider directly, so include order matters. Color-plane indexes must match firmware HMEM layout.

## Test/Build Signals
Build validates macro availability through include chains. Runtime validation is correctly ordered R/G/B/Y histogram data.
