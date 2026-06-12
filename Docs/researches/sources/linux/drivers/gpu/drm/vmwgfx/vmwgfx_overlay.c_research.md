# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_overlay.c

## Purpose
Implements the legacy VMware video overlay stream support. It handles stream claim/unclaim, buffer pinning, escape command emission, pause/resume around scanout moves, and the overlay control ioctl.

## Important APIs/data structures
Important structures are `vmw_overlay`, `vmw_stream`, `vmw_escape_header`, and `vmw_escape_video_flush`. Public entry points include `vmw_overlay_ioctl()`, `vmw_overlay_num_overlays()`, `vmw_overlay_num_free_overlays()`, `vmw_overlay_claim()`, `vmw_overlay_unref()`, `vmw_overlay_init()`, `vmw_overlay_close()`, `vmw_overlay_pause_all()`, and `vmw_overlay_resume_all()`.

## Control flow
The ioctl validates overlay support, resolves the user stream resource, locks the overlay, and either stops the stream or looks up the BO and updates it. Updating stops the old stream when buffers change, pins the new buffer in VRAM or GMR depending on display backend, emits video register escape commands plus a flush command, saves arguments for resume, and references the BO while active.

## Dependencies
Depends on vmwgfx BO helpers, stream resource lookup, FIFO escape command support, SVGA overlay/escape headers, TTM placement, and the active display unit selection.

## Integration points
Legacy KMS paths call pause/resume while moving scanout buffers. Userspace accesses this through vmwgfx overlay stream ioctls, and stream IDs are managed as vmwgfx resources.

## Risks
Only one stream is supported by `VMW_MAX_NUM_STREAMS`. State is protected by a mutex, but buffer pin/unpin failures during pause/resume can leave streams stopped or logged as warnings. The path depends on deprecated virtual hardware overlay capabilities.

## Test/build signals
Build coverage comes with vmwgfx. Runtime signals include correct overlay capability reporting, successful stream claim/control/unref, visible video overlay updates, and clean close without forgotten buffers.
