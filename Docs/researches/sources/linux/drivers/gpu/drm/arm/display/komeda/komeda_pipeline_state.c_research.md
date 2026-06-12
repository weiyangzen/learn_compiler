# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_pipeline_state.c

## Purpose
This file builds and validates dynamic Komeda data-flow state for DRM atomic commits. It assigns pipelines/components to CRTCs, planes, and writeback connectors; validates resource constraints; creates layer/scaler/split/merge/compositor/improc/timing paths; releases unused resources; and drives update/disable masks.

## Important APIs/data structures
Exported APIs include `komeda_pipeline_get_old_state()`, `pipeline_composition_size()`, `komeda_complete_data_flow_cfg()`, `komeda_build_layer_data_flow()`, `komeda_build_layer_split_data_flow()`, `komeda_build_wb_data_flow()`, `komeda_build_wb_split_data_flow()`, `komeda_build_display_data_flow()`, `komeda_release_unclaimed_resources()`, `komeda_pipeline_disable()`, and `komeda_pipeline_update()`. It fills all component state types declared in `komeda_pipeline.h`.

## Control flow
Plane checks call layer data-flow builders, which validate framebuffer/layer limits, optionally allocate a scaler, and feed compiz inputs. Split paths divide one plane or writeback stream into left/right flows, optionally use splitter/merger hardware, and handle scaler crop/overlap. CRTC checks validate display output from compiz through improc to timing controller, including color depth/format and color-management coefficients. Resource-release code unbinds components no longer active. Commit update walks changed component masks and invokes chip `update()` or `disable()`, while pipeline disable may run in two phases for standalone-disabled components.

## Dependencies
It depends on DRM atomic/print, Linux clock, Komeda device/KMS/pipeline/framebuffer/color helpers, and chip callbacks for validation and downscaling clock checks.

## Integration points
`komeda_plane.c` and `komeda_crtc.c` are the primary callers. `komeda_private_obj.c` provides the private state objects this file mutates. D71 component callbacks consume the completed states during hardware update.

## Risks
This is the highest-risk generic file: resource ownership must prevent two users from binding the same component or pipeline, split math must remain correct for rotation/YUV/scaling/enhancement, and stale component state must be disabled in the correct phase. Clock-ratio and downscaling checks depend on adjusted mode timing.

## Test/build signals
Signals include atomic commits for overlay z-ordering, split and non-split scaling, writeback scaling, dual-pipeline composition, color-management changes, resource release after plane disable, and no busy-resource false positives across repeated commits.
