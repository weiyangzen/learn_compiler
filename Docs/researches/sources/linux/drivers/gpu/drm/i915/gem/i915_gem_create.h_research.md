# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_create.h

## Purpose
`i915_gem_create.h` declares the dumb-buffer creation entry point exported from `i915_gem_create.c`.

## Important APIs/Data Structures
- `i915_gem_dumb_create(struct drm_file *, struct drm_device *, struct drm_mode_create_dumb *)` creates a GEM-backed dumb buffer and returns pitch, size, and handle through the DRM dumb-create args.
- Forward declarations keep the header lightweight.

## Control Flow
No runtime logic is implemented in the header.

## Dependencies
- Forward declares `struct drm_file`, `struct drm_device`, and `struct drm_mode_create_dumb`.
- The implementation depends on GEM object creation and memory-region code.

## Integration Points
- Included by ioctl/display glue that wires DRM dumb-buffer creation to i915's GEM allocator.
- Shares implementation file with create/create-ext ioctls even though those functions are not declared here.

## Risks
- The narrow header surface means direct callers only see dumb-create; additional create helpers are intentionally private or declared elsewhere.
- Signature drift would break DRM mode-create integration at compile time.

## Test/Build Signals
- Compile coverage from the DRM driver setup catches declaration mismatches.
- Functional validation is through dumb-buffer creation and framebuffer tests.
