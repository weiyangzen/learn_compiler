# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_morph.h

## Purpose
This header exposes allocation helpers for morphing tables used by geometric distortion and chromatic aberration correction.

## Important APIs/Data Structures
The APIs are `ia_css_morph_table_allocate(width, height)` and `ia_css_morph_table_free(me)`. They operate on `struct ia_css_morph_table` from `ia_css_types.h`, including per-plane X/Y coordinate arrays.

## Control Flow
Callers allocate a table sized for the correction grid, fill coordinate planes, pass the pointer through ISP configuration, and free it after CSS no longer references it.

## Dependencies
It includes `ia_css_types.h`, which defines `IA_CSS_MORPH_TABLE_NUM_PLANES` and the table layout.

## Integration Points
`struct ia_css_isp_config` carries `morph_table` into pipe/stream ISP configuration. GDC-related binaries consume the coordinate arrays.

## Risks
`ia_css_isp_config` documentation says morph tables are pointer-copied, not deep-copied, so lifetime bugs can cause use-after-free. Width/height mismatches with binary expectations can produce distorted output.

## Test/Build Signals
Compile checks allocator declarations. Runtime validation is visual/geometric correctness and no faults when enabling GDC/morph correction.
