# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_va.c

## Purpose
This file implements user-visible overlay stream resources for vmwgfx's video/overlay path. It exposes ioctls to claim and unreference streams and a lookup helper that translates user handles to hardware stream IDs.

## Important APIs/data structures
`struct vmw_stream` embeds `struct vmw_simple_resource` and stores the allocated overlay `stream_id`. `va_stream_func` describes the simple resource type: no guest memory, non-evictable, system-domain, TTM object type `VMW_RES_STREAM`, initialization through `vmw_overlay_claim()`, destruction through `vmw_overlay_unref()`, and ioctl response handle assignment.

## Control flow
`vmw_stream_claim_ioctl()` delegates resource creation to `vmw_simple_resource_create_ioctl()`, which calls `vmw_stream_init()` to claim an overlay stream and returns a userspace handle. `vmw_stream_unref_ioctl()` releases the caller's TTM ref object. `vmw_user_stream_lookup()` looks up the simple resource by handle, extracts the hardware stream ID, overwrites the input ID with that stream ID, and returns a referenced `vmw_resource`.

## Dependencies
The file depends on vmwgfx BO/driver/resource-private headers, simple resource infrastructure, TTM object files/ref objects, DRM file-private conversion, and overlay claim/unref helpers.

## Integration points
Overlay command submission and ioctl paths use `vmw_user_stream_lookup()` to validate user stream handles and obtain the hardware stream ID needed by SVGA overlay commands.

## Risks
Handle and hardware ID are different namespaces; callers must use the rewritten `inout_id` after lookup. `vmw_stream_hw_destroy()` warns if overlay unref fails, so leaks or double-destroys can surface as warnings. The simple resource has no guest memory and cannot be evicted, so lifetime is purely object/refcount driven.

## Test/build signals
Build coverage is vmwgfx overlay/simple-resource support. Runtime tests should claim streams, lookup handles, submit overlay work, unreference handles, and verify cleanup when file descriptors close.
