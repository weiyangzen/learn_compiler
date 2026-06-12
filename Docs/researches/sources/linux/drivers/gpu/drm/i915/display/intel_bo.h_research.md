# Research: sources/linux/drivers/gpu/drm/i915/display/intel_bo.h

## Purpose

`intel_bo.h` declares the i915 display buffer-object adapter API. It gives display code a small, memory-manager-neutral set of BO operations implemented by `intel_bo.c` through parent-driver callbacks.

## Important APIs and Data Structures

- Property queries: `intel_bo_is_tiled()`, `intel_bo_is_userptr()`, `intel_bo_is_shmem()`, and `intel_bo_is_protected()`.
- Access and mapping operations: `intel_bo_key_check()`, `intel_bo_fb_mmap()`, and `intel_bo_read_from_page()`.
- Diagnostics: `intel_bo_describe()`.
- Framebuffer BO lifecycle: `intel_bo_framebuffer_init()`, `intel_bo_framebuffer_fini()`, and `intel_bo_framebuffer_lookup()`.
- Forward declarations cover DRM file, GEM object, framebuffer command, display, framebuffer, `seq_file`, and VMA types.

## Control Flow

The header defines no logic. Callers use it when they need BO properties, framebuffer setup/teardown, mmap, page reads, or description from display code. `intel_bo.c` handles the actual delegation to the parent interface.

## Dependencies

The header includes `<linux/types.h>` for fixed-width types such as `u64`. It avoids including DRM and i915 implementation headers by using forward declarations, which keeps display users decoupled from parent BO internals.

## Integration Points

This API sits between display framebuffer/panel/debug code and the parent GEM/memory-management implementation. It is especially important for display code that must remain isolated from implementation-specific BO types while still handling framebuffer objects.

## Risks

The prototypes imply that `struct drm_gem_object` instances are valid and tied to a DRM device that can be converted to `struct intel_display`. Callers must respect object lifetime and locking rules owned by the parent BO implementation. Extending this header should preserve the adapter boundary rather than leaking parent-specific structures into display code.

## Test and Build Signals

Build signals are successful compilation of display users without needing parent BO private headers. Runtime signals come from the implementation: framebuffer init/fini lookup success, correct mmap behavior, page-read correctness, and optional debug descriptions.
