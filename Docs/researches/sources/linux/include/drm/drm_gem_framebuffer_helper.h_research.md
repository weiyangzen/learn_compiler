# Research: sources/linux/include/drm/drm_gem_framebuffer_helper.h

## Purpose
`drm_gem_framebuffer_helper.h` declares helpers for creating and operating DRM framebuffers backed by GEM objects.

## Important APIs/Data Structures
`AFBC_VENDOR_AND_TYPE_MASK` and `drm_is_afbc()` identify ARM AFBC modifiers. APIs include `drm_gem_fb_get_obj()`, `drm_gem_fb_destroy()`, `drm_gem_fb_create_handle()`, framebuffer init/create variants, dirty-enabled create, `drm_gem_fb_vmap()`, `drm_gem_fb_vunmap()`, CPU access begin/end, and `drm_gem_fb_afbc_init()`.

## Control Flow
Framebuffer creation looks up GEM handles from a mode command, validates format information, initializes a framebuffer with funcs, and stores per-plane GEM objects. Mapping helpers vmap all backing GEM objects and derive data addresses. CPU access helpers bracket cache or dma-buf access around CPU reads/writes. Destroy releases GEM object references.

## Dependencies
It includes dma-buf and `iosys-map` headers, and forward-declares AFBC framebuffer, device, file, format info, framebuffer funcs, GEM object, and FB command structures.

## Integration Points
It is the main bridge between GEM memory managers and KMS framebuffers. It integrates with framebuffer funcs, fbdev helpers, shadow-plane helpers, AFBC layout validation, and dirty framebuffer support.

## Risks
Per-plane GEM object lookup must match format plane count and offsets. CPU access must be paired and directionally correct. AFBC modifier detection covers vendor/type bits but drivers still need detailed layout validation. Imported dma-buf mappings may fail.

## Test/Build Signals
Tests should cover multi-plane GEM framebuffer creation, handle creation, vmap/vunmap failure unwinding, begin/end CPU access, dirty framebuffer path, and AFBC init with valid and invalid modifiers.
