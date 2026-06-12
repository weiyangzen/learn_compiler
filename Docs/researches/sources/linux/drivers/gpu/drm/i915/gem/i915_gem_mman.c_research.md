# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_mman.c

## Purpose

This file implements i915 GEM mmap support. It covers the legacy CPU mmap ioctl, mmap-offset allocation, CPU and GTT fault handlers, mmap revocation, framebuffer mmap setup, and fake-offset management for multiple mapping types.

## Important APIs and Data Structures

Public functions include `i915_gem_mmap_ioctl()`, `i915_gem_mmap_gtt_version()`, `i915_gem_mmap_offset_ioctl()`, `i915_gem_mmap()`, `i915_gem_dumb_mmap_offset()`, `i915_gem_fb_mmap()`, `i915_gem_object_release_mmap_gtt()`, `__i915_gem_object_release_mmap_gtt()`, `i915_gem_object_runtime_pm_release_mmap_offset()`, and `i915_gem_object_release_mmap_offset()`.

Key data structures are `struct i915_mmap_offset`, `struct vm_area_struct`, `struct vm_fault`, `struct i915_vma`, and object fields `mmo.offsets`, `userfault_count`, and `userfault_link`. Mapping types are `I915_MMAP_TYPE_GTT`, `WC`, `WB`, `UC`, and `FIXED`.

## Control Flow

The legacy `i915_gem_mmap_ioctl()` validates platform and flags, looks up an object, checks its backing file and range, calls `vm_mmap()`, and optionally changes the VMA page protection to write-combine.

Mmap-offset ioctls choose a mapping type from UAPI flags and call `__assign_mmap_offset_handle()`, which locks the object and either uses backend fixed offsets or attaches an `i915_mmap_offset` in the DRM vma offset manager. Offsets are cached per object in an rb tree by mmap type.

`i915_gem_mmap()` resolves a fake offset to either an `i915_mmap_offset` or backend VMA node under RCU, takes an object reference, and calls `i915_gem_object_mmap()`. That function installs anonymous-file mapping state, page protections, vm ops, readonly restrictions, and private data.

`vm_fault_cpu()` pins pages and remaps the object scatterlist directly. `vm_fault_gtt()` obtains runtime PM, locks the object with ww backoff, pins pages, binds or partially binds a GGTT VMA, checks snoop/coherency rules, pins fences, remaps the GGTT aperture PFNs, marks userfault tracking, and tracks writes. Revocation functions unmap CPU PTEs when GTT mappings become invalid.

## Dependencies

The file depends on DRM vma offset manager APIs, Linux mmap and VM fault APIs, runtime PM, GGTT/VMA pinning, eviction, reset locks, object locking/pinning, TTM backend mmap hooks, and tracepoints.

## Integration Points

It is the userspace mmap ABI for GEM objects and integrates with object lifetime teardown in `i915_gem_object.c`. It also supports dumb-buffer mmap, fbdev/framebuffer mmap, runtime suspend revocation, and GTT userfault lists managed by the GGTT.

## Risks

Fault handlers must avoid mapping readonly objects writable, must handle runtime PM and reset locking correctly, and must convert kernel errors to VM fault codes accurately. GTT mappings require revocation when fences or aperture placement change; stale mappings can corrupt data. Fake-offset rb tree and vma offset manager lifetime must stay synchronized with object free and file close.

## Test and Build Signals

Build signals include vm ops signatures and DRM mmap API compatibility. Runtime signals include mmap-offset ABI tests for all mapping flags, GTT fault and partial-view tests, readonly mmap rejection, runtime suspend revocation, framebuffer mmap, dumb-buffer mmap, and selftests included through `selftests/i915_gem_mman.c`.
