# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_create.c

## Purpose
`i915_gem_create.c` implements GEM buffer object creation ioctls and dumb-buffer creation for i915. It validates sizes and memory-region placements, initializes objects through memory-region backends, handles create extensions, and publishes new GEM handles to userspace.

## Important APIs/Data Structures
- Public APIs: `__i915_gem_object_create_user()`, `i915_gem_dumb_create()`, `i915_gem_create_ioctl()`, and `i915_gem_create_ext_ioctl()`.
- Internal helpers: `object_max_page_size()`, `object_set_placements()`, `i915_gem_publish()`, and `__i915_gem_object_create_user_ext()`.
- `struct create_ext` tracks placement regions, placement mask, allocation flags, and optional PAT index during extension parsing.
- Create extensions: memory regions, protected content, and PAT index.

## Control Flow
Object creation flushes free objects, rounds requested size to the maximum placement page size, rejects zero or oversized allocations, allocates a GEM object, records placements, calls the selected memory-region `init_object()`, applies flags, and returns the object. Publishing creates a DRM GEM handle and drops the allocation reference.

The legacy create ioctl always uses system memory. Dumb create derives format from bpp, computes pitch/size, prefers local memory when present, creates the object, and returns handle/size/pitch. Extended create parses user extensions, defaults to system memory if no placement is supplied, validates CPU-access placement rules, sets GPU-only/protected/PAT state as requested, creates the object, and publishes the handle.

## Dependencies
- DRM format and print helpers, i915 memory region APIs, local memory APIs, PXP protected-content checks, user extension walker, tracing, and GEM object allocation.
- Uses `intel_dumb_fb_max_stride()` from display code for dumb-buffer pitch constraints.

## Integration Points
- Provides ioctl backend for `DRM_IOCTL_I915_GEM_CREATE` and create-ext paths.
- Memory-region placement integrates system memory, local memory, private region filtering, and min page-size alignment.
- Protected content integrates with PXP availability.
- PAT programming integrates with platforms at Xe_LPG and newer through `i915_gem_object_set_pat_index()`.

## Risks
- Placement arrays are stored either as a single region pointer into `i915->mm.regions` or as allocated arrays; cleanup must match `n_placements`.
- `NEEDS_CPU_ACCESS` requires multiple placements including system memory, otherwise local-memory-only objects might not be CPU accessible.
- PAT extension is gated by graphics version and maximum PAT index; incorrect gating exposes unsupported cache attributes.
- Dumb-buffer pitch logic must avoid overflow and respect display max stride.

## Test/Build Signals
- Build coverage comes from GEM ioctl and display dumb-buffer paths.
- Runtime signals include create/create-ext ioctl tests, memory-region placement tests, protected-content allocation tests, PAT index tests, and dumb-buffer mmap/framebuffer tests.
- Tracepoint `i915_gem_object_create` confirms successful object initialization.
