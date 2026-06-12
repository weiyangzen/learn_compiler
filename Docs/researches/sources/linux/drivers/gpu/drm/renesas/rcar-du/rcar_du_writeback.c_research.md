# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.c

## Purpose
This file implements DRM writeback support for R-Car DU when the VSP compositor can output the composed frame to memory. It validates writeback framebuffers, maps their memory for VSP access, queues jobs, and signals completion from the VSP callback path.

## Important APIs and Data Structures
The public functions are `rcar_du_writeback_init()`, `rcar_du_writeback_setup()`, and `rcar_du_writeback_complete()`. Private state includes `struct rcar_du_wb_conn_state`, which adds format metadata to `drm_connector_state`, and `struct rcar_du_wb_job`, which stores sg tables for the writeback framebuffer. `writeback_formats` limits supported formats to RGB formats.

## Control Flow
Connector helper setup returns no-EDID modes bounded by DRM mode-config limits. During atomic check, the encoder helper verifies that a writeback job framebuffer matches the CRTC mode size and has a supported DU format. Job preparation allocates private job data and maps the framebuffer through `rcar_du_vsp_map_fb()`. Atomic flush calls `rcar_du_writeback_setup()`, which fills `vsp1_du_writeback_config` and queues the writeback job. Completion calls `drm_writeback_signal_completion()`.

## Dependencies
The implementation depends on DRM writeback helpers, DRM atomic helpers, local DU format lookup, CRTC helpers, and the VSP framebuffer mapping APIs. It uses VSP1 writeback configuration types through the writeback header.

## Integration Points
`rcar_du_vsp_atomic_flush()` calls setup for every flush, and `rcar_du_vsp_complete()` calls complete when VSP reports `VSP1_DU_STATUS_WRITEBACK`. CRTC initialization owns the writeback connector stored in `rcrtc->writeback`.

## Risks
Only RGB output is supported because VSP emits RGB to DU and cannot independently convert for writeback. The job private pointer must be present before setup reads sg tables. Size and format validation are atomic-check responsibilities; bypassing them would produce invalid VSP memory programming.

## Test and Build Signals
Requires `CONFIG_DRM_RCAR_WRITEBACK`. Runtime signals are successful writeback connector creation, atomic commits with `WRITEBACK_FB_ID`, expected rejection of wrong-size or unsupported-format framebuffers, and completion events after VSP writeback status.
