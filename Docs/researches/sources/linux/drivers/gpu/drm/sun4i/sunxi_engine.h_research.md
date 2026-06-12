# Research: sources/linux/drivers/gpu/drm/sun4i/sunxi_engine.h

## Purpose
This header defines the common engine abstraction used by the sun4i/sun8i DRM driver family. It provides a shared operation table for display engine behavior and a container for engine identity, registers, OF node, and list membership.

## Important APIs/Data Structures
`struct sunxi_engine_ops` contains optional hooks for atomic begin/check, commit, color correction, vblank quirks, and mode setting, plus mandatory `layers_init`. `struct sunxi_engine` stores the ops pointer, device node, regmap, numeric id, and list head. Inline helpers `sunxi_engine_commit()` and `sunxi_engine_layers_init()` dispatch through ops.

## Control Flow
The header implements small inline dispatchers. Commit is called only if both ops and commit callback exist. Layer initialization returns the engine-provided plane array or `ERR_PTR(-ENOSYS)` if the callback is missing.

## Dependencies
It forward declares DRM core structures and relies on regmap/list/error-pointer definitions being visible in including compilation units. It mirrors DRM CRTC helper concepts for atomic lifecycle integration.

## Integration Points
CRTC and driver code use this abstraction to treat different sunxi display engines uniformly. Mixer implementations provide `sunxi_engine_ops` and layer initialization functions that create UI/VI planes.

## Risks
`layers_init` is documented mandatory but the inline helper still handles absence with `-ENOSYS`; callers must not assume a non-error result. Optional callbacks require null checks at call sites unless using provided helpers.

## Test/Build Signals
Build signals are successful compilation of engine implementations and users. Runtime signals include successful layer initialization, atomic commits reaching engine-specific hooks, and correct behavior when optional hooks are absent.
