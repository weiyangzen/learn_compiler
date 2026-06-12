# Research: sources/linux/drivers/gpu/drm/drm_writeback.c

## Purpose
This file implements DRM writeback connector support, exposing hardware that writes CRTC output into memory buffers instead of a display sink. It creates writeback-specific properties, manages writeback jobs, and provides out-fence signaling.

## Important APIs/Data Structures
Exported APIs include `drm_writeback_connector_init`, `drm_writeback_connector_init_with_encoder`, `drmm_writeback_connector_init`, `drm_writeback_prepare_job`, `drm_writeback_queue_job`, `drm_writeback_cleanup_job`, `drm_writeback_signal_completion`, and `drm_writeback_get_out_fence`. Important data structures are `struct drm_writeback_connector`, `struct drm_writeback_job`, `struct dma_fence`, and connector properties `WRITEBACK_FB_ID`, `WRITEBACK_PIXEL_FORMATS`, and `WRITEBACK_OUT_FENCE_PTR`.

## Control Flow
Initialization creates shared mode config properties if absent, initializes a writeback connector, attaches an encoder, creates a pixel-format blob, initializes the job queue and fence context, and attaches properties to the connector object. Managed initialization also registers cleanup that drops blobs and drains queued jobs. `drm_writeback_set_fb` allocates a connector-state job on demand and assigns the target framebuffer. `prepare_job` calls optional connector helper preparation, then marks the job prepared. Queueing transfers job ownership from connector state into the connector's ordered job list. Completion removes the oldest job, signals and drops its out fence, then schedules deferred cleanup because framebuffer release can sleep.

## Dependencies
The code depends on DRM connector, encoder, property, framebuffer, managed-resource, helper-vtable, and dma-fence APIs. It also uses the global `system_long_wq` for deferred cleanup.

## Integration Points
Writeback-capable display drivers call these initialization helpers during connector setup, use atomic properties to receive target framebuffers and out-fence requests, queue jobs in hardware submission order, and call `drm_writeback_signal_completion` when hardware finishes. Userspace sees these connectors only after enabling the writeback client capability.

## Risks
Correct job ordering is required: each queued job must have exactly one completion signal and hardware must complete jobs in the same order. Cleanup cannot happen directly in interrupt context. Property lifetime is global to `mode_config`, so failed initialization and cleanup paths must avoid dangling property pointers. Userspace commits affecting the same resources before the out-fence signals are documented as undefined.

## Test/Build Signals
Build signals include dma-fence ops and exported writeback helpers. Runtime signals include visible writeback properties, immutable pixel-format blob contents, valid sync-file fences returned through `WRITEBACK_OUT_FENCE_PTR`, one queued job per writeback commit, and fence signaling on hardware completion or error status.
