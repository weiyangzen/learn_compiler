# Research: sources/linux/include/drm/drm_panic.h

## Purpose
`drm_panic.h` declares panic-screen support for DRM scanout buffers and locking primitives that let panic code safely draw to display-visible memory in extremely constrained contexts.

## Important APIs/Data Structures
The central structure is `struct drm_scanout_buffer`, containing format, iosys maps for planes, optional page arrays, width, height, pitch, optional `set_pixel()` callback, and private callback data. Panic locking is exposed through `drm_panic_trylock()`, `drm_panic_lock()`, and `drm_panic_unlock()` when `CONFIG_DRM_PANIC` is enabled. QR-code support optionally declares `drm_panic_qr_max_data_size()` and `drm_panic_qr_generate()`.

## Control Flow
Panic rendering code attempts to acquire the DRM device panic lock, inspects invariant plane and framebuffer state, writes pixels through `set_pixel`, mapped memory, or temporary page mappings, then releases the lock. When DRM panic is disabled, the lock helpers are inline stubs that always permit access.

## Dependencies
The header depends on module/types, iosys maps, `drm_device.h`, and DRM format metadata. It also relies on `drm_mode_config.panic_lock` being present in the device mode configuration when enabled.

## Integration Points
This header intersects with atomic state swap, plane state invariants, framebuffer pinning, panic notifiers, and optional panic QR-code payload generation. It is relevant to drivers that can expose a linear scanout buffer or a safe panic-time pixel writer.

## Risks
Panic context forbids normal sleeping locks and many allocations. The comments explicitly warn that hardware state is trustworthy only if protected by the panic lock, and that begin/end framebuffer access state is not safe. Bad format, pitch, or page-array metadata can corrupt memory during panic output.

## Test/Build Signals
Build signals are `CONFIG_DRM_PANIC` and `CONFIG_DRM_PANIC_SCREEN_QR_CODE`. Practical tests should compile both stub and enabled paths, validate lock use in atomic contexts, and exercise scanout buffer rendering with mapped, paged, and driver-provided pixel paths.
