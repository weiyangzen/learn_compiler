# Research: sources/linux/drivers/gpu/drm/i915/display/intel_color_pipeline.h

## Purpose
`intel_color_pipeline.h` declares the plane color pipeline initialization API used by i915 plane setup code.

## Important APIs/Data Structures
- Exports `intel_color_pipeline_plane_init(struct drm_plane *plane, enum pipe pipe)`.
- Forward declares `struct drm_plane` and `enum pipe` to keep the header minimal.

## Control Flow
- A plane initialization path includes this header and calls `intel_color_pipeline_plane_init()` after enough plane/display context exists to decide HDR and 3D LUT capability.
- The function returns zero when no pipeline is needed or when property creation succeeds; negative errors propagate setup failures.

## Dependencies
- Consumers need DRM plane definitions and i915 pipe enums in their implementation files.
- Implementation depends on `intel_color_pipeline.c` and DRM colorop/property helpers.

## Integration Points
- Bridges plane construction code to the color UAPI exposed by `intel_color_pipeline.c`.
- The resulting property influences later plane state carrying colorop blobs consumed by `intel_color.c`.

## Risks
- A caller must pass the correct pipe for the plane; 3D LUT capability is pipe-sensitive.
- Since unsupported planes return success without adding properties, callers must not assume the property exists after a successful call.

## Test/Build Signals
- Compile-time validation catches signature drift.
- Plane initialization tests should confirm supported HDR planes gain the property and unsupported planes do not fail initialization.
