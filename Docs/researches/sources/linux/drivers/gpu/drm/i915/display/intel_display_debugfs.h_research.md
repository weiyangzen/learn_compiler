# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_debugfs.h

## Purpose
This header exposes the display, connector, and CRTC debugfs registration entry points while compiling them out to no-op stubs when debugfs support is disabled.

## Important APIs/Data Structures
- Forward declarations: `struct intel_connector`, `struct intel_crtc`, and `struct intel_display`.
- `intel_display_debugfs_register(struct intel_display *display)`.
- `intel_connector_debugfs_add(struct intel_connector *connector)`.
- `intel_crtc_debugfs_add(struct intel_crtc *crtc)`.
- `CONFIG_DEBUG_FS` conditional no-op inline definitions.

## Control Flow
When `CONFIG_DEBUG_FS` is enabled, callers link to the implementations in `intel_display_debugfs.c`. Otherwise calls compile to empty inline functions, preserving call sites without runtime checks.

## Dependencies
- No included headers; uses forward declarations to keep this interface lightweight.
- Compile-time dependency on `CONFIG_DEBUG_FS` for selecting real declarations versus stubs.

## Integration Points
- Used by driver registration and DRM object registration paths to add display-specific debugfs files.
- Allows production kernels without debugfs to keep the same probe/register flow without conditional code at each call site.

## Risks
- Callers must not rely on side effects from debugfs registration because all functions are no-ops when debugfs is disabled.
- Interface expansion should keep the stub declarations synchronized with the real declarations.

## Test/Build Signals
- Build both `CONFIG_DEBUG_FS=y` and `CONFIG_DEBUG_FS=n` configurations to verify declaration/stub parity.
- Runtime validation is the presence or absence of expected debugfs files under DRM debugfs roots.
