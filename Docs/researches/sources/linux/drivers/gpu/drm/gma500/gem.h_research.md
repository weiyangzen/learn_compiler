# Research: sources/linux/drivers/gpu/drm/gma500/gem.h

## Purpose
This header defines the GMA500 GEM object wrapper and declares GEM and GEM memory-management APIs.

## Important APIs/Data Structures
`struct psb_gem_object` embeds `struct drm_gem_object` and tracks the GTT resource, GTT offset, GART pin count, stolen backing flag, mmap pin flag, and backing pages. `to_psb_gem_object()` converts a DRM GEM object to the wrapper. Declarations cover create, pin, unpin, memory init/fini/resume.

## Control Flow
Only the inline container conversion has executable behavior. Other content is declarations and structure layout.

## Dependencies
Depends on Linux kernel types and DRM GEM core. The implementation relies on GTT and MMU code, but those are not included directly here.

## Integration Points
Included by framebuffer, fbdev, GEM implementation, and display code that needs to pin scanout/cursor buffers. The structure layout is also assumed by GTT resume resource walking in `gem.c`.

## Risks
The `in_gart` field is both a pin count and an initial marker for stolen objects, so users must treat it carefully. The public structure exposes implementation details to other files, increasing coupling. The `pages` pointer is valid only after non-stolen pinning.

## Test/Build Signals
Build signals are successful compilation of all users of `to_psb_gem_object()`. Runtime signals are balanced pin/unpin behavior and correct cleanup paths for stolen and normal GEM objects.
