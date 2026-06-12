# Research: sources/linux/drivers/gpu/drm/amd/display/modules/color/color_table.h

## Purpose
Declares the fixed sizing and accessors for color module lookup tables used by PQ and de-PQ transfer-function generation.

## Important APIs/data structures
Defines `NUM_PTS_IN_REGION` as 16, `NUM_REGIONS` as 32, and `MAX_HW_POINTS` as their product. `enum table_type` distinguishes `type_pq_table` and `type_de_pq_table`. Declares table initialization, lookup, and state-setting functions.

## Control flow
No executable control flow is present. Consumers call the declared helpers to test, obtain, and mark table initialization state.

## Dependencies
Includes `dc_types.h`, which provides `struct fixed31_32` and display color-related type context.

## Integration points
Used by `color_gamma.c` and implemented by `color_table.c`. The sizing constants define hardware curve point counts shared by gamma calculation and table storage.

## Risks
Changing the region or point constants affects hardware curve generation, cached table sizes, and hardcoded PQ table alignment. Invalid enum use is handled only by implementation-side `NULL` or false returns.

## Test/build signals
Build success verifies consistent declarations. Functional signals include `MAX_HW_POINTS` matching gamma code expectations and precomputed PQ/de-PQ tables having enough space for all generated points plus extra entries.
