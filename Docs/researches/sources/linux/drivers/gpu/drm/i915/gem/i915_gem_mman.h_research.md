# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_mman.h

## Purpose

This header declares the GEM mmap and mmap-offset support API. It exposes object mmap revocation helpers, DRM mmap entry points, dumb-buffer offset support, runtime PM mmap cleanup, and framebuffer mmap support.

## Important APIs and Data Structures

Declared functions include `i915_gem_mmap_gtt_version()`, `i915_gem_mmap()`, `i915_gem_dumb_mmap_offset()`, `__i915_gem_object_release_mmap_gtt()`, `i915_gem_object_release_mmap_gtt()`, `i915_gem_object_runtime_pm_release_mmap_offset()`, `i915_gem_object_release_mmap_offset()`, and `i915_gem_fb_mmap()`.

The header references `struct vm_area_struct`, `struct drm_i915_gem_object`, `struct i915_mmap_offset`, `struct drm_file`, and `struct drm_device`.

## Control Flow

The header has no executable flow. It groups functions by mmap entry, offset generation, mapping release, and fb mmap integration.

## Dependencies

It includes Linux mm type definitions and basic types. Full object, DRM, and VMA manager definitions are pulled by implementation files.

## Integration Points

The DRM file mmap hook calls `i915_gem_mmap()`. GEM object teardown calls mmap release helpers. Dumb-buffer and framebuffer code call offset or mmap wrappers. Runtime suspend paths call runtime PM release helpers for userfault mappings.

## Risks

The split between `__i915_gem_object_release_mmap_gtt()` and `i915_gem_object_release_mmap_gtt()` matters: the underscored helper assumes the caller already satisfies locking and wakeref requirements. Using the wrong helper risks missing serialization with user page faults.

## Test and Build Signals

Compilation validates prototypes and included type visibility. Runtime mmap tests, suspend/resume tests, and display framebuffer mmap tests validate consumers of this API.
