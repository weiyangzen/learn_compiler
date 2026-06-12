# Research: sources/linux/drivers/gpu/drm/arm/display/komeda/komeda_wb_connector.c

## Purpose
Implements Komeda DRM writeback connector creation and atomic validation. It exposes each CRTC pipeline writeback layer as a DRM writeback connector when the pipeline has writeback hardware.

## Important APIs/Data Structures
- `komeda_kms_add_wb_connectors()` iterates CRTCs and attaches writeback connectors.
- `komeda_wb_connector_add()` allocates `struct komeda_wb_connector`, discovers supported writeback formats, and calls `drm_writeback_connector_init()`.
- `komeda_wb_encoder_atomic_check()` validates an active CRTC and builds Komeda writeback data flow.
- `struct komeda_data_flow_cfg` carries composition input/output dimensions, blend mode, rotation, and split-flow state.
- Connector and encoder callbacks are provided through `komeda_wb_connector_funcs`, `komeda_wb_conn_helper_funcs`, and `komeda_wb_encoder_helper_funcs`.

## Control Flow
Initialization walks all KMS CRTCs, skips CRTCs without `master->wb_layer`, allocates a connector wrapper, collects layer FourCCs from the format table, initializes the DRM writeback connector, and records display color capabilities from the pipeline improc block. Atomic writeback starts in the encoder check: no job is a no-op, inactive CRTCs are rejected, connector-only changes avoid a full modeset, data flow is initialized from the writeback framebuffer and current composition size, and Komeda data-flow builders program either normal or split writeback routing.

## Dependencies
- DRM writeback, connector, framebuffer, and atomic helper APIs.
- Komeda KMS internals from `komeda_dev.h` and `komeda_kms.h`.
- Pipeline helpers such as `pipeline_composition_size()`, `komeda_complete_data_flow_cfg()`, `komeda_build_wb_data_flow()`, and `komeda_build_wb_split_data_flow()`.

## Integration Points
- The connector is tied to the CRTC index mask passed into `drm_writeback_connector_init()`.
- Writeback formats come from the Komeda layer format table and are released with `komeda_put_fourcc_list()`.
- Atomic CRTC state is modified by clearing `connectors_changed` for writeback-only connector changes to avoid unnecessary modesets.

## Risks
- `conn_st->writeback_job->fb` is central to the data-flow setup; callers must only enter that path when a job exists.
- Split writeback depends on data-flow completion setting `dflow.en_split` correctly.
- Mode enumeration intentionally returns no modes and `fill_modes()` returns zero, so writeback mode handling depends on explicit framebuffer/job validation.

## Test/Build Signals
- Build coverage requires `CONFIG_DRM_KOMEDA` paths that include writeback support.
- Runtime signals are successful writeback connector registration, accepted atomic commits with writeback jobs, and `-EINVAL` for inactive CRTC or out-of-range modes.
- Format validation is indirectly exercised by writeback framebuffer creation and atomic check.
