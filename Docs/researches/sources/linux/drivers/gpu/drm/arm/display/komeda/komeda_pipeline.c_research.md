# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_pipeline.c

## Purpose
This file manages static Komeda pipeline and component topology. It adds/destroys pipelines and components, resolves component slots by ID, assembles supported input/output links, finds slave pipelines, and dumps pipeline/component metadata and registers.

## Important APIs/data structures
Exported APIs include `komeda_pipeline_add()`, `komeda_pipeline_destroy()`, `komeda_pipeline_get_component()`, `komeda_pipeline_get_first_component()`, `komeda_component_add()`, `komeda_component_destroy()`, `komeda_pipeline_get_slave()`, `komeda_assemble_pipelines()`, `komeda_pipeline_dump()`, and `komeda_pipeline_dump_register()`.

## Control flow
Chip enumeration calls `komeda_pipeline_add()` followed by repeated `komeda_component_add()` calls. Component add maps IDs to pipeline slots, enforces sequential layer/scaler addition, records supported input masks, and updates `avail_comps`. Assembly verifies each component's inputs exist, builds reverse `supported_outputs`, assigns right-layer partners for split, and disables unsupported dual-link configurations. Destruction walks available component bits, frees components, releases clocks and OF nodes, then frees the pipeline.

## Dependencies
It depends on Linux OF/seq_file, DRM print APIs, generic Komeda device/KMS/pipeline headers, and `malidp_utils` bit helpers.

## Integration points
D71 component enumeration uses the add APIs. Generic pipeline-state validation uses component lookup and output pickup. Debugfs register dump calls `komeda_pipeline_dump_register()`.

## Risks
Component ID to slot mapping is central and includes cross-pipeline compiz/improc lookup, so invalid IDs can corrupt topology. Layer split relies on a later layer with matching type. Dual-link DT is downgraded if the timing controller cannot support it.

## Test/build signals
Signals include probe-time pipeline dumps with expected components, successful slave detection for cross-pipeline compositor inputs, correct split-layer pairing, and debugfs dumps for every available component.
