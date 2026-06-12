# Research: sources/linux/drivers/gpu/drm/i915/display/intel_bo.c

## Purpose

`intel_bo.c` is a display-layer adapter for buffer-object operations supplied by the parent driver through `display_parent_interface`. It lets display code query and operate on GEM buffer objects without depending directly on a specific memory-manager implementation.

## Important APIs and Data Structures

- `intel_bo_is_tiled()`, `intel_bo_is_userptr()`, `intel_bo_is_shmem()`, and `intel_bo_is_protected()` query buffer-object properties.
- `intel_bo_key_check()` validates BO access keys or protection requirements through the parent callback.
- `intel_bo_fb_mmap()` maps framebuffer BO memory into a VMA.
- `intel_bo_read_from_page()` reads bytes from a BO page at an offset.
- `intel_bo_describe()` emits optional BO details into a `seq_file`.
- `intel_bo_framebuffer_init()`, `intel_bo_framebuffer_fini()`, and `intel_bo_framebuffer_lookup()` delegate framebuffer-specific BO lifetime and lookup operations.
- Every function derives `struct intel_display *display` from `obj->dev` or accepts it directly, then dispatches into `display->parent->bo`.

## Control Flow

Each wrapper is a single-step delegation. Property queries with optional parent callbacks return false when the callback is absent. Optional description is skipped when the callback is absent. Required operations call the parent callback directly and return its result. Framebuffer lookup passes `display->drm`, the file pointer, and the user mode command to the parent interface.

## Dependencies

The file includes DRM GEM types and `drm/intel/display_parent_interface.h`, plus `intel_bo.h`, `intel_display_core.h`, and `intel_display_types.h`. It assumes `display->parent` and `display->parent->bo` are initialized by the embedding driver before display code calls these wrappers.

## Integration Points

Display framebuffer code can call these wrappers to avoid direct knowledge of i915 GEM internals. Debugfs or diagnostic paths can call `intel_bo_describe()`. mmap, page-read, framebuffer creation, and lookup paths cross from display code into parent BO services through this adapter.

## Risks

Only some callbacks are checked for NULL. `is_protected`, `key_check`, `fb_mmap`, `read_from_page`, `framebuffer_init`, `framebuffer_fini`, and `framebuffer_lookup` are assumed mandatory; missing parent callbacks would crash. Because this is a thin wrapper, correctness depends on the parent implementation honoring the expected lifetime, locking, mmap, and framebuffer contracts. The optional-query false default is conservative but may hide missing functionality if a caller expects a positive property response.

## Test and Build Signals

Build signals include availability of the parent display interface and DRM GEM declarations. Runtime validation should cover framebuffer creation/destruction, GEM lookup from a DRM file, mmap of framebuffer BOs, debugfs BO description, and property queries for tiled, userptr, shmem, and protected objects under the active parent driver.
