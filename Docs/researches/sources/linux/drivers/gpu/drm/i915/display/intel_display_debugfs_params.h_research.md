# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_debugfs_params.h

## Purpose
This header declares the display-parameter debugfs registration helper.

## Important APIs/Data Structures
- Forward declaration: `struct intel_display`.
- `void intel_display_debugfs_params(struct intel_display *display)`.

## Control Flow
The header has no runtime flow. It exposes the implementation in `intel_display_debugfs_params.c` to the main display debugfs registration code.

## Dependencies
- No included headers; it uses a forward declaration for minimal coupling.
- Implementation depends on debugfs, display core state, and display parameter definitions.

## Integration Points
- Included by `intel_display_debugfs.c`.
- Bridges global debugfs registration and the generic parameter table in `intel_display_params.h`.

## Risks
- The declaration is unconditional, so build configuration must ensure the implementation is compiled when referenced.
- Any signature change must be mirrored in the caller and implementation.

## Test/Build Signals
- Build/link coverage validates that the function is available to the debugfs implementation.
- Runtime debugfs smoke tests should confirm the params directory is created under the DRM debugfs root.
