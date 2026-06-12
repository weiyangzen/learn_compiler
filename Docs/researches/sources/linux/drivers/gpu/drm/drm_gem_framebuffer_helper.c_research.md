# Research: sources/linux/drivers/gpu/drm/drm_gem_framebuffer_helper.c

## Purpose

This file provides framebuffer helpers for drivers whose `struct drm_framebuffer` is backed directly by GEM objects. It validates framebuffer creation from GEM handles, installs standard framebuffer callbacks, maps and unmaps framebuffer planes for CPU access, coordinates dma-buf CPU access for imported buffers, and validates AFBC-specific framebuffer layout requirements.

## Important APIs/Data Structures

- `drm_gem_fb_get_obj()` returns the GEM object stored in `fb->obj[plane]`.
- `drm_gem_fb_init_with_funcs()` initializes a caller-provided framebuffer after looking up GEM handles and validating minimum plane sizes.
- `drm_gem_fb_create_with_funcs()`, `drm_gem_fb_create()`, and `drm_gem_fb_create_with_dirty()` allocate and initialize standard GEM-backed framebuffers.
- `drm_gem_fb_destroy()` and `drm_gem_fb_create_handle()` implement standard framebuffer destroy and GETFB handle creation callbacks.
- `drm_gem_fb_vmap()` and `drm_gem_fb_vunmap()` map or unmap every GEM object backing a framebuffer.
- `drm_gem_fb_begin_cpu_access()` and `drm_gem_fb_end_cpu_access()` call dma-buf CPU-access hooks for imported GEM objects.
- AFBC support uses `struct drm_afbc_framebuffer` plus constants for header size, superblock alignment, tiled-header alignment, and body-start alignment.

## Control Flow

- Framebuffer creation starts by optionally rejecting unsupported atomic pixel format/modifier combinations.
- For each format plane, `drm_gem_fb_init_with_funcs()` looks up the userspace GEM handle, computes plane width, height, minimum pitch, offset, and required object size, and rejects too-small backing objects.
- If validation succeeds, `drm_gem_fb_init()` fills the base framebuffer metadata, stores the GEM object pointers, and calls `drm_framebuffer_init()`.
- Destroy drops every GEM object reference held by the framebuffer, cleans up the framebuffer core object, and frees the framebuffer allocation.
- vmap maps each framebuffer plane through `drm_gem_vmap()`. On a later plane failure it walks backward and unmaps already mapped objects. Optional `data[]` entries are copies of map entries advanced by framebuffer offsets.
- CPU access begin walks all planes and calls `dma_buf_begin_cpu_access()` only for imported GEM objects. If a later begin fails, already-begun planes are ended in reverse. End always walks in reverse.
- AFBC initialization computes aligned dimensions and compressed size from the modifier block size, tiled-header bit, format bpp, headers, and body alignment, then verifies that plane zero is large enough.

## Dependencies

- DRM framebuffer, format, fourcc, damage, and modeset helpers provide framebuffer metadata, plane dimensions, modifiers, and dirtyfb behavior.
- GEM core provides object lookup, handle creation, object references, vmap/vunmap, and imported-object checks.
- dma-buf CPU access APIs are used to synchronize imported framebuffer objects before direct kernel CPU access.
- AFBC validation depends on DRM format metadata and AFBC modifier bit definitions.

## Integration Points

- Drivers can use `drm_gem_fb_create()` or `drm_gem_fb_create_with_dirty()` as `drm_mode_config_funcs.fb_create`.
- Drivers with custom framebuffer structs can allocate their own object and call `drm_gem_fb_init_with_funcs()`.
- Atomic and shadow-buffer helpers use `drm_gem_fb_get_obj()`, `drm_gem_fb_vmap()`, and `drm_gem_fb_vunmap()` to prepare framebuffer data for display updates.
- GETFB paths call the framebuffer `create_handle` callback, which this file implements for GEM-backed framebuffers.
- AFBC-capable drivers can call `drm_gem_fb_afbc_init()` after the base GEM framebuffer initialization.

## Risks

- The generic size check is intentionally general; drivers with stricter alignment, tiling, pitch, or modifier rules must validate those before or around these helpers.
- `drm_gem_fb_get_obj()` returns a borrowed pointer, not a new reference. Callers must not outlive the framebuffer reference that owns the GEM objects.
- vmap error unwinding must keep plane order correct or mappings leak.
- Imported buffers require begin/end CPU access pairing; missing the end call can leave dma-buf exporters in an incorrect synchronization state.
- AFBC bpp handling has a TODO because some formats need special-cased bpp until all format metadata is encoded consistently.

## Test/Build Signals

- Build signal: KMS drivers using GEM framebuffer helpers compile with exported create, destroy, vmap, CPU-access, and AFBC helpers.
- ADDFB2 signal: framebuffer creation should reject missing handles, unsupported format/modifier pairs, and GEM objects smaller than computed minimum plane sizes.
- Mapping signal: shadow-buffered or software-update drivers should be able to vmap all planes, access offset-adjusted `data[]`, and cleanly unwind failures.
- Imported-buffer signal: dma-buf backed framebuffers should issue begin/end CPU access around kernel CPU reads or writes.
- AFBC signal: AFBC framebuffer creation should reject unsupported block-size modifiers and undersized compressed backing objects.
