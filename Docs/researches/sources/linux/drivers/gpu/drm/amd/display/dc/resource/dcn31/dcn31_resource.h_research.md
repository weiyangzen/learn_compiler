# Research: sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.h

## Purpose

This header exposes the DCN 3.1 resource-pool API and several reusable DCN31 bandwidth/DML/link helpers. It is broader than the DCN 3.0.x headers because later resource implementations can reuse its validation, DML population, writeback, MCIF, DET buffer, and encoder-switch logic.

## Important APIs and Data Structures

- `TO_DCN31_RES_POOL(pool)` downcasts a generic `struct resource_pool` pointer to `struct dcn31_resource_pool`.
- `extern struct _vcs_dpi_ip_params_st dcn3_1_ip` exposes the DCN31 DML IP table.
- `struct dcn31_resource_pool` wraps `struct resource_pool base`.
- `dcn31_validate_bandwidth()` runs the DCN31 validation flow.
- `dcn31_calculate_wm_and_dlg()` wraps DCN31 watermark/DLG calculation.
- `dcn31_populate_dml_pipes_from_context()` fills and patches DML pipe parameters.
- `dcn31_populate_dml_writeback_from_context()` and `dcn31_set_mcif_arb_params()` expose writeback-related DML setup.
- `dcn31_create_resource_pool()` is the factory.
- `dcn31_get_det_buffer_size()` queries the DML DET buffer size chosen during validation.
- `dcn31_update_dc_state_for_encoder_switch()` updates stream/pipe/audio state for encoder switching.
- Temporary PHY PLL register definitions backfill missing B0-specific generated headers.

## Control Flow

The header itself has no executable control flow. Its declarations allow DCN31 helpers to be called from the DCN31 C file and reused by adjacent DCN generations.

## Dependencies

It includes `core_types.h` and relies on DC core structures such as `struct dc`, `struct dc_state`, `struct pipe_ctx`, `struct audio_output`, and DML pipe parameter typedefs. It also relies on `container_of` being available to users of the downcast macro through normal kernel/DC include chains.

## Integration Points

The resource factory integrates with ASIC initialization. The validation and DML functions integrate through `struct resource_funcs` tables, including reuse by DCN314. The encoder-switch function integrates with link training and DP rate switching paths. Temporary register defines integrate with clock-source register setup when generated headers do not yet provide those names.

## Risks

This header exports several helpers that are tightly coupled to DCN31 assumptions, so reuse by later generations must be deliberate and checked against their DML and hardware differences. The temporary register block can conflict with future generated headers, although it is protected by `#ifndef regPHYPLLF_PIXCLK_RESYNC_CNTL`. Downcast correctness depends on the pointed resource pool actually being embedded in `struct dcn31_resource_pool`.

## Test and Build Signals

Builds should verify that all declared helpers match their C definitions and that temporary register definitions do not collide with generated headers. Integration tests should verify any generation reusing these helpers still validates bandwidth, populates DML pipes, handles writeback, and performs encoder switching correctly.
