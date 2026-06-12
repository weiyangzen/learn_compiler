# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ioctls.h

## Purpose

This header centralizes prototypes for i915 GEM ioctl handlers. It provides a single declaration point for object creation, execution, mmap, cache/domain, tiling, wait, busy, userptr, pread/pwrite, and related GEM ioctl entry points.

## Important APIs and Data Structures

All functions share the DRM ioctl shape: `int handler(struct drm_device *dev, void *data, struct drm_file *file)`. Declared handlers include `i915_gem_execbuffer2_ioctl()`, `i915_gem_create_ioctl()`, `i915_gem_mmap_ioctl()`, `i915_gem_mmap_offset_ioctl()`, `i915_gem_get_caching_ioctl()`, `i915_gem_set_caching_ioctl()`, `i915_gem_set_domain_ioctl()`, and others.

Only `struct drm_device` and `struct drm_file` are forward-declared here. The typed `data` payload for each ioctl is supplied by UAPI structures included in implementation files or ioctl dispatch tables.

## Control Flow

The header has no runtime control flow. Its role is to keep ioctl handler signatures consistent across GEM implementation files and the DRM ioctl registration layer.

## Dependencies

It depends only on DRM core type names. Each implementation file pulls in the UAPI payload declarations and driver internals it needs.

## Integration Points

This header is included by GEM implementation files that cross-call ioctl handlers and by code that registers or references the handlers. In this work item, `i915_gem_domain.c`, `i915_gem_mman.c`, and `i915_gem_execbuffer.c` all expose functions declared here.

## Risks

Prototype drift between this header and implementations would break build linkage or ioctl dispatch. Because all payloads pass through `void *data`, each handler must perform its own payload-specific validation in the implementation.

## Test and Build Signals

Compilation is the primary signal for this header. Runtime ioctl tests validate that each declared handler correctly interprets its UAPI payload and returns stable ABI error codes.
