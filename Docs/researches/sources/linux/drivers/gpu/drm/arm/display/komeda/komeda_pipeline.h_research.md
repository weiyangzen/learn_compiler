# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.h

## Purpose
This header defines the generic Komeda pipeline model, component subclasses, private atomic states, data-flow configuration, callback contracts, and pipeline/component APIs.

## Important APIs/data structures
Key structures include `komeda_component`, `komeda_component_state`, `komeda_component_output`, `komeda_layer`, `komeda_scaler`, `komeda_compiz`, `komeda_splitter`, `komeda_merger`, `komeda_improc`, `komeda_timing_ctrlr`, their state variants, `komeda_data_flow_cfg`, `komeda_pipeline_funcs`, `komeda_pipeline`, and `komeda_pipeline_state`. Component IDs and masks describe layers, scalers, compositor blocks, improc blocks, merger/splitter, writeback, and timing controller.

## Control flow
The header declares the API flow: chip code adds static pipeline resources; KMS private-object setup creates atomic state for each pipeline/component; plane/CRTC/writeback checks build data flows; commits update or disable components; debugfs dumps register state.

## Dependencies
It depends on DRM atomic/helper types, Linux types, `malidp_utils.h`, and Komeda color-management definitions.

## Integration points
This is the shared contract among D71 enumeration/programming, generic atomic state construction, KMS plane/CRTC code, and debug dumping.

## Risks
State structs are consumed by chip callbacks through `container_of` conversions, so layout and type matching are critical. `KOMEDA_COMPONENT_N_INPUTS` caps compositor and component input arrays. Data-flow fields such as split crop/overlap/rotation have cross-file semantics.

## Test/build signals
Compile signals include successful use of every conversion macro and callback prototype. Runtime signals include valid atomic resource assignment, update/disable masks, scaling/split correctness, and component dump consistency.
