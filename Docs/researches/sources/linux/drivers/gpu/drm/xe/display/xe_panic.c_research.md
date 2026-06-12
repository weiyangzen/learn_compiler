# Research: sources/linux/drivers/gpu/drm/xe/display/xe_panic.c

## Purpose
This file implements the Xe display panic scanout interface used by DRM panic support to write pixels into the active framebuffer during panic output.

## Important APIs/data structures
- `struct intel_panic` stores a Xe resource cursor and vmap for panic-time framebuffer access.
- `xe_panic_setup()` prepares access to the framebuffer BO backing the scanout buffer.
- `xe_panic_page_set_pixel()` writes one pixel through the mapped panic buffer.
- `xe_panic_kunmap()` tears down panic mapping state.
- `xe_display_panic_interface` publishes the panic callbacks.

## Control flow
Setup obtains the Intel framebuffer and backing Xe BO, initializes a resource cursor over BO memory, and prepares an IOSYS map. Pixel writes compute an address within the current scanout buffer and store the requested color. Cleanup releases any temporary mapping state.

## Dependencies
The file depends on DRM cache and panic helpers, the Intel display parent interface, Intel framebuffer/display types, Xe BO resource cursor helpers, and IOSYS map access.

## Integration points
`xe_display.c` installs the panic interface. DRM panic rendering can then draw directly into the framebuffer selected by the shared Intel display layer.

## Risks
Panic paths run in constrained contexts, so allocations, locking, and cache operations must stay minimal. Framebuffer memory may live in VRAM or system memory, and mapping assumptions must match the BO resource. Pixel format handling is only as complete as the callback implementation.

## Test/build signals
Build signal is linkage of `xe_display_panic_interface`. Runtime validation comes from DRM panic test paths showing visible panic output without faults on active scanout buffers.
