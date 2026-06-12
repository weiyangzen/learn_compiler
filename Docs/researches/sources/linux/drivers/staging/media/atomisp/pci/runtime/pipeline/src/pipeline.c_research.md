# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/pipeline/src/pipeline.c

## Purpose
This file implements pipeline lifecycle, stage creation/destruction, SP thread mapping, start/stop event dispatch, stage lookup, zoom-stage selection, and input/output port configuration.

## Important APIs/data structures
Static maps are `pipeline_num_to_sp_thread_map[IA_CSS_PIPELINE_NUM_MAX]` and `pipeline_sp_thread_list[SH_CSS_MAX_SP_THREADS]`. Public APIs implement the header contract. Internal helpers include `pipeline_stage_create()`, `pipeline_stage_destroy()`, `pipeline_init_sp_thread_map()`, `pipeline_map_num_to_sp_thread()`, `pipeline_unmap_num_to_sp_thread()`, `pipeline_init_defaults()`, `ia_css_pipeline_set_zoom_stage()`, and `ia_css_pipeline_configure_inout_port()`.

## Control flow
Module init clears thread maps. Pipeline create applies defaults. Stage add validates descriptor, uses the previous stage output as input when needed, creates/auto-allocates output and VF frames, and appends to the list. Finalize numbers stages, selects the zoom stage based on pipe ID, and configures port bits. Start initializes SP pipeline state and enqueues a start event; stop enqueues a stop event and uninitializes SP state. Clean destroys all stages and resets defaults.

## Dependencies
It depends on HMM, CSS debug tracing, SP control, software-event constants, `ia_css_bufq`, frame allocation/freeing, and binary/firmware metadata structures.

## Integration points
Frame runtime provides auto-allocated stage buffers. Buffer queue runtime delivers PSYS start/stop events. ISYS resource registration reads pipeline IO status. Debug code dumps thread-map information.

## Risks
The source contains stray duplicated comment terminators in the shown code, so compile validation is important. `ia_css_pipeline_get_sp_thread_id()` rejects keys beyond both pipeline max and pipe-id count, which may be stricter than `IA_CSS_PIPELINE_NUM_MAX`. Start uses local `pipe_num = 0` rather than `pipeline->pipe_num`, which can surprise multi-pipeline use.

## Test/build signals
Tests should compile this file, create/finalize/clean pipelines with auto buffers, verify map/unmap exhaustion, start/stop with SP running and stopped, and assert output/VF frame cleanup on stage creation failures.
