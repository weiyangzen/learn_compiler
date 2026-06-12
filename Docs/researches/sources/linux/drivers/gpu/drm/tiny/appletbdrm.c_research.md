# Research: sources/linux/drivers/gpu/drm/tiny/appletbdrm.c

## Purpose
Implements a USB DRM/KMS driver for Apple Touch Bar displays. It discovers USB bulk endpoints, queries display information, exposes a fixed non-desktop connector, and sends damaged framebuffer regions to the device through a private USB protocol.

## Important APIs/Data Structures
Private protocol structures include request/response headers, simple messages, information response, frame descriptors, framebuffer update requests, footers, and update responses. `struct appletbdrm_device` embeds DRM objects and USB endpoint/display data. `struct appletbdrm_plane_state` extends shadow plane state with per-commit request/response buffers.

## Control Flow
Probe finds bulk endpoints, allocates the DRM device, records endpoint addresses, sets DMA device when available, sends GET_INFORMATION and readiness messages, initializes mode config, registers DRM, and clears the display. Atomic plane check computes damage frame sizes and allocates a protocol request. Atomic update converts/copies damaged rectangles into device-coordinate frames, sends the request, reads update-complete, and checks timestamps. Disable clears the display. Disconnect unplugs and shuts down DRM.

## Dependencies
Depends on Linux USB, allocation, endian/unaligned helpers, DRM atomic, damage, format conversion, GEM shmem, GEM framebuffer, shadow plane, connector, CRTC, encoder, and probe helpers.

## Integration Points
Built by `tiny/Makefile` under `DRM_APPLETBDRM`. It is self-contained and does not use local headers. Userspace interacts through standard DRM/KMS and dumb/shmem framebuffer paths.

## Risks
The USB protocol contains unknown fields and strict message sizes. Coordinate conversion swaps axes and inverts Y, so damage handling is easy to regress. Allocation in atomic check must be freed in plane-state destroy. Probe has an early `drm_err` call before `drm` is initialized if endpoint discovery fails.

## Test/Build Signals
Expected signals are successful USB match for vendor/product/interface class, valid display info with 24 bpp and expected pixel format, DRM registration, fixed connector mode, successful damage updates, matching update timestamps, and display clear on disable/shutdown.
