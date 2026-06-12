# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.h

## Purpose

`dml21_translation_helper.h` declares the DML 2.1 bridge functions that translate DC objects and DML programming outputs back and forth between the display core state and the DML2.1 model.

## Important APIs/Data Structures

- `dml21_populate_dml_init_params()` fills DML2 initialization parameters from DC, configuration options, SOC bounding box, IP caps, and PMO options.
- `dml21_map_dc_state_into_dml_display_cfg()` converts a `dc_state` into `dml2_context.v21.display_config`.
- `dml21_copy_clocks_to_dc_state()` and `dml21_extract_watermark_sets()` copy calculated DML clocks and watermark registers into DC bandwidth state.
- `dml21_map_hw_resources()` seeds DML-to-DC pipe mapping metadata.
- `dml21_get_pipe_mcache_config()` and `dml21_set_dc_p_state_type()` translate DML mcache and pstate decisions into DC pipe fields.
- `map_plane_to_dml21_display_cfg()` and `dml21_init_min_clocks_for_dc_state()` expose mapping and blank-state clock initialization helpers.

## Control Flow

The header has no runtime control flow. It forward-declares DC and DML structs, then exposes translation and mapping APIs implemented in `dml21_translation_helper.c`.

## Dependencies

It relies on type definitions from other DML/DC headers included by translation units. The declarations reference `struct dml2_context`, `struct dml2_configuration_options`, `struct dml2_initialize_instance_in_out`, DC state types, watermark unions, pipe contexts, plane states, and DML2 mcache/programming descriptor types.

## Integration Points

The DML21 wrapper uses these APIs during initialization, validation, programming, mcache programming, and post-programming copyout. They are the boundary between DML2.1's internal display configuration and the AMD DC driver's `dc_state`, `pipe_ctx`, clock, watermark, and resource mapping structures.

## Risks

Most declarations operate on mutable shared contexts. Call ordering matters: mapping must run before lookup/copyout helpers can use the mapping arrays, and mode programming must run before clocks, watermarks, mcache, and pstate outputs are meaningful.

The header exposes translation helpers without documenting ownership or lifetime of pointed-to DC objects. Callers must ensure referenced stream, plane, pipe, and DML programming storage remains valid.

## Test/Build Signals

Successful compilation of the DML21 wrapper and translation implementation is the basic signal. Behavioral validation should cover initialization for supported DCN revisions, DC-to-DML mapping for streams with and without planes, clock/watermark copyout after programming, mcache viewport translation, and pstate type mapping for vactive, vblank, DRR, and SubVP methods.
