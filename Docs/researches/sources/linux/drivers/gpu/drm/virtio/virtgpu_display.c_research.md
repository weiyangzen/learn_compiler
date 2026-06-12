# Research: sources/linux/drivers/gpu/drm/virtio/virtgpu_display.c

## Purpose
Implements virtio-gpu KMS display objects: virtual CRTCs, connectors, encoders, framebuffer creation, mode config, vblank handling, and scanout initialization.

## Important APIs/Data Structures
`struct virtio_gpu_output` from the shared header is initialized per scanout. `virtio_gpu_framebuffer_init()` creates framebuffer wrappers. `virtio_gpu_modeset_init()` and `virtio_gpu_modeset_fini()` manage mode config lifetime.

## Control Flow
Modeset init creates DRM mode config, sets size limits, disables modifiers, initializes each output with primary/cursor planes, CRTC, connector, and encoder, initializes vblank, and resets mode config. CRTC flush marks modeset needs and handles vblank events. Connector mode probing uses EDID when present or fallback modes based on host display info.

## Dependencies
Uses DRM atomic, damage, EDID, framebuffer, probe, simple KMS, vblank helpers, and virtio-gpu plane/object APIs.

## Integration Points
Called from `virtio_gpu_init()` after virtqueues and feature probing. Plane updates perform actual set-scanout commands, while CRTC mode set disables scanout or marks modeset state.

## Risks
Framebuffer creation accepts only host byte-order XRGB/ARGB formats. Mode validation treats preferred modes specially and may reject host-provided dimensions outside a small tolerance. Connectors are virtual and detection depends on display info.

## Test/Build Signals
Runtime signals include virtual connectors, fallback 1024x768 mode, EDID modes when available, vblank events, and successful page flips/atomic commits.
