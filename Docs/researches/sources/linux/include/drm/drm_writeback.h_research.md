# Research: sources/linux/include/drm/drm_writeback.h

## Purpose
`drm_writeback.h` declares DRM writeback connector support, allowing display hardware to write composed frames into framebuffer targets and signal completion fences.

## Important APIs/Data Structures
`struct drm_writeback_connector` embeds a connector, may embed an internal encoder, stores a pixel formats blob, job queue protected by `job_lock`, fence timeline context, fence lock, sequence number, and timeline name. `struct drm_writeback_job` stores connector backpointer, prepared flag, cleanup work, queue link, target framebuffer, output fence, and driver-private pointer. APIs initialize connectors with internal or external encoders, initialize managed writeback connectors, set framebuffer on connector state, prepare/queue/cleanup jobs, signal completion, and get the output fence.

## Control Flow
Drivers initialize a writeback connector with supported formats. Atomic state sets the writeback framebuffer, prepares a job to hold references and create fences, queues it for hardware execution, then signals completion with a status when hardware finishes. Cleanup may be deferred through work to drop framebuffer references safely.

## Dependencies
The header includes DRM connector and encoder definitions plus Linux workqueue support. It references DMA fences and connector state through included headers.

## Integration Points
Writeback integrates with atomic connector state, encoder plumbing, KMS properties for pixel formats and output fences, framebuffer lifetime, and hardware completion interrupt paths.

## Risks
Job queue ordering and fence signaling must match hardware completion order. Failing to prepare or clean up jobs leaks framebuffer/fence references. Drivers using external encoders must not rely on the embedded encoder field.

## Test/Build Signals
Tests should cover connector initialization variants, supported format blob creation, framebuffer assignment, job prepare/queue/cleanup, output fence retrieval, completion signaling with success and error status, and teardown with queued jobs.
