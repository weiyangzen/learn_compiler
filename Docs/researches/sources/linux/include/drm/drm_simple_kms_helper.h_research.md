# Research: sources/linux/include/drm/drm_simple_kms_helper.h

## Purpose
`drm_simple_kms_helper.h` declares a simplified KMS pipeline abstraction that bundles one CRTC, one plane, and one encoder for simple display drivers. The file notes this helper is deprecated in favor of regular atomic helpers for new code.

## Important APIs/Data Structures
`struct drm_simple_display_pipe_funcs` contains callbacks for mode validation, enable/disable, check, update, framebuffer prepare/cleanup/access, vblank enable/disable, and optional CRTC/plane state reset/duplicate/destroy hooks. `struct drm_simple_display_pipe` embeds `drm_crtc`, `drm_plane`, `drm_encoder`, an optional connector pointer, and callback table. APIs include bridge attachment, pipe initialization, simple encoder initialization, and managed simple encoder allocation.

## Control Flow
A driver initializes a simple display pipe with formats, modifiers, callbacks, and connector. Atomic helper paths call the pipe callbacks to validate modes, prepare framebuffers, enable/disable scanout, update planes, manage vblank, and handle state duplication.

## Dependencies
The header includes DRM CRTC, encoder, and plane headers. It references connectors and bridges through declarations in included DRM headers.

## Integration Points
The helper is a convenience layer over KMS objects and atomic commit machinery, useful for small display drivers with one straightforward pipeline.

## Risks
The deprecation note is a design signal: new drivers should avoid depending on this wrapper. Because it bundles objects, drivers with nontrivial routing, multiple planes, or custom atomic state can outgrow it quickly. Callback omissions can break framebuffer access or vblank behavior.

## Test/Build Signals
Build coverage should compile pipe init and managed encoder allocation users. Runtime checks should cover mode validation, bridge attachment, enable/update/disable ordering, framebuffer prepare/cleanup, vblank callbacks, and state reset/duplicate/destroy paths.
