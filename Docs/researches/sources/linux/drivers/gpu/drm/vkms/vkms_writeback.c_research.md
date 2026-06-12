# Research: sources/linux/drivers/gpu/drm/vkms/vkms_writeback.c

## Purpose
This file implements VKMS writeback connector support. It validates writeback framebuffers, maps writeback targets, connects jobs to the composer, and creates the virtual writeback encoder and connector for configured CRTCs.

## Important APIs/data structures
- `vkms_wb_formats[]` lists writeback output formats accepted by the connector.
- `vkms_wb_atomic_check()` validates writeback job framebuffer dimensions against the CRTC mode and delegates to DRM writeback checks.
- `vkms_wb_prepare_job()` allocates `struct vkms_writeback_job`, maps the target framebuffer, stores a framebuffer reference, and sets `job->priv`.
- `vkms_wb_cleanup_job()` unmaps, drops references, disables the composer, and frees job-private state.
- `vkms_wb_atomic_commit()` marks writeback pending in `vkms_crtc_state`, queues the DRM writeback job, and installs the pixel writer and full-frame rects.
- `vkms_enable_writeback_connector()` creates the virtual writeback encoder and connector.

## Control flow
During atomic check, the connector ignores empty jobs, then validates the target framebuffer size against the active mode. Job preparation maps the framebuffer before commit. Atomic commit enables the composer, records the active writeback job under `composer_lock`, queues the job with DRM writeback core, assigns a format-specific pixel writer, and initializes source and destination rectangles. Cleanup reverses preparation after the job completes.

## Dependencies
The file depends on DRM atomic, writeback, EDID/probe, GEM framebuffer and shmem helpers, VKMS format conversion helpers, and VKMS private output/composer state.

## Integration points
`vkms_output_init()` calls `vkms_enable_writeback_connector()` for CRTCs with writeback enabled. The composer observes `active_writeback` and `wb_pending` in `vkms_crtc_state` and writes into the mapped `vkms_frame_info` using the selected pixel writer.

## Risks
`vkms_wb_atomic_commit()` assumes `connector_state->writeback_job` and its framebuffer are present when called for a real job. Format coverage must match `vkms_wb_formats[]` and `get_pixel_write_function()`. Composer enable/disable is tied to writeback cleanup, so incomplete cleanup can leave composition active. Mode-size validation rejects otherwise legal differently sized targets.

## Test/build signals
Build signals include successful DRM writeback connector initialization and pixel-write helper linkage. Runtime signals include writeback connector enumeration, rejection of mismatched framebuffer sizes, successful mmap and vunmap of writeback targets, writeback completion events, and CRC or pixel comparisons for every writeback format.
