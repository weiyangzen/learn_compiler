# Research: sources/linux/drivers/gpu/drm/i915/gvt/fb_decoder.h

## Purpose
`fb_decoder.h` defines register-field masks and decoded display-plane data structures for Intel GVT framebuffer inspection. It exposes the primary-plane and cursor-plane decode APIs.

## Important APIs and Data Structures
The header defines bit shifts and masks for primary plane, pipe source size, cursor fields, and sprite fields. `enum GVT_FB_EVENT` names framebuffer mode-set and display-flip events. `enum DDI_PORT` maps DDI port identifiers. The major data structures are `struct intel_vgpu_primary_plane_format`, `struct intel_vgpu_sprite_plane_format`, and `struct intel_vgpu_cursor_plane_format`, each carrying enable state, format, address, GPA, position, size, and layout metadata.

## Control Flow
This header does not implement control flow, but its structures match the decode flow in `fb_decoder.c`: read virtual display registers, fill one of the plane-format structures, and return it to display or dmabuf integration code.

## Dependencies
The file includes Linux types and forward declares `struct intel_vgpu`. Its users need DRM format definitions, i915 display register macros, and GTT translation helpers supplied by other GVT/i915 headers.

## Integration Points
`gvt.h` includes this header so framebuffer decode APIs are available to the wider GVT subsystem. The output structures are suitable handoff objects for display refresh, flip handling, and buffer export code that needs guest framebuffer layout rather than raw MMIO values.

## Risks
Sprite plane structures and masks are declared here, but the listed implementation file only exports primary and cursor decode functions. Consumers must not assume sprite decoding is implemented just because the format structure exists. The structures expose both GMA base and GPA base, so callers need to understand which address space is expected by downstream code.

## Test and Build Signals
Compile-time users should validate that field masks match the targeted i915 register generation. Runtime tests should verify that decoded structures are fully initialized on success and that disabled or unsupported planes produce clear error returns.
