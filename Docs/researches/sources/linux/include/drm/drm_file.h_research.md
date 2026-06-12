# Research: sources/linux/include/drm/drm_file.h

## Purpose
`drm_file.h` defines DRM minor nodes, per-open file state, pending events, file operation entry points, and fdinfo memory accounting helpers.

## Important APIs/Data Structures
`enum drm_minor_type` assigns ABI-visible primary, control, render, and accel node classes. `struct drm_minor` binds a minor number to a device and debugfs roots. `struct drm_pending_event` tracks completions, optional userspace event, DMA fence, target file, and list links. `struct drm_file` stores client capabilities, master/authentication state, pid/client ID, minor, GEM handle IDR, syncobj xarray, driver private data, framebuffer/blob/event lists, PRIME per-file cache, client name, and debugfs client directory. APIs cover client type checks, file errors, pid update, minor acquire/release, open/read/release/poll, event reserve/cancel/send, memory stats printing, fdinfo display, and mock file creation.

## Control Flow
Opening a DRM node creates `drm_file`, associates it with a minor, initializes per-file GEM/syncobj/event state, and calls driver open. Events are reserved against per-file event space, placed on pending lists, then delivered with `drm_send_event()` to the ready list and `drm_read()`. Closing unwinds pending events, framebuffers, blobs, GEM handles, PRIME caches, and driver private state.

## Dependencies
The header includes Linux types, completion, IDR, xarray, DRM UAPI, and `drm_prime.h`. It forward-declares dma fences, DRM device/printer, device, and file.

## Integration Points
It integrates with DRM character devices, GEM handle lookup, framebuffer ownership, KMS event delivery, PRIME sharing, sync objects, debugfs clients, fdinfo usage stats, and master/authentication logic.

## Risks
Event-space accounting prevents memory exhaustion and must be paired correctly on reserve/cancel/send. Master pointer lifetime requires locking or `drm_file_get_master()` patterns outside this header. GEM object IDR entries can be transiently NULL. Client capability bits affect UAPI behavior and must be set carefully.

## Test/Build Signals
Runtime tests include primary/render/accel open paths, authentication/master transitions, event delivery and close-before-signal cleanup, GEM handle lifecycle, framebuffer list cleanup, fdinfo memory stats, and poll/read behavior. Build catches UAPI and type dependency regressions.
