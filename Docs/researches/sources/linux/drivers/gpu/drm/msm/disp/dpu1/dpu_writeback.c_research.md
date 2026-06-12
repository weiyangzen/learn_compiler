# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.c

## Purpose
`dpu_writeback.c` implements the DRM writeback connector glue for DPU. It advertises writeback modes, validates writeback jobs, and delegates job preparation/cleanup to the DPU encoder.

## Important APIs/Data Structures
The exported API is `dpu_writeback_init()`. Internally, `dpu_wb_conn_get_modes()`, `dpu_wb_conn_atomic_check()`, `dpu_wb_conn_prepare_job()`, and `dpu_wb_conn_cleanup_job()` populate `drm_connector_helper_funcs`. The code uses `struct dpu_wb_connector` to associate a DRM writeback connector with its encoder and max line width.

## Control Flow
Initialization allocates `dpu_wb_connector`, stores `maxlinewidth`, attaches helper funcs, and calls `drmm_writeback_connector_init()` with supported formats and encoder. Mode probing adds no-EDID modes limited by catalog `max_mixer_width` and mode-config max height. Atomic check allows inactive/no-job states, fetches CRTC state, compares writeback framebuffer size to mode size, enforces max line width and linear modifier, then runs the DRM writeback connector check helper. Job callbacks ignore empty jobs and otherwise call `dpu_encoder_prepare_wb_job()` or `dpu_encoder_cleanup_wb_job()`.

## Dependencies
It depends on DRM EDID, framebuffer, atomic writeback helpers, `dpu_writeback.h`, `dpu_kms`, and DPU encoder writeback callbacks.

## Integration Points
`dpu_writeback_init()` is used by DPU writeback encoder setup. Atomic commits involving writeback route through this connector before encoder physical writeback programming. Mode limits tie back to the DPU hardware catalog.

## Risks
The mode list intentionally uses `max_mixer_width` instead of max writeback line width because wider modes can fail later SSPP bandwidth checks; this is conservative but can reject possible future dual-SSPP/source-split writeback. Only linear modifiers are accepted. Framebuffer and mode dimensions must match exactly.

## Test/Build Signals
Build requires DRM writeback helpers and DPU encoder writeback hooks. Runtime signals include successful writeback connector creation, valid mode enumeration, atomic failures for mismatched framebuffer sizes/modifiers, and prepare/cleanup pairing around writeback jobs.
