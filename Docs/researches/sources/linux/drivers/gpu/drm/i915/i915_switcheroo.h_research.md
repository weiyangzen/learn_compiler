# Research: sources/linux/drivers/gpu/drm/i915/i915_switcheroo.h

## Purpose
`i915_switcheroo.h` declares the i915 entry points for VGA switcheroo registration and cleanup.

## Important APIs/data structures
It forward-declares `struct drm_i915_private` and declares `i915_switcheroo_register(struct drm_i915_private *i915)` and `i915_switcheroo_unregister(struct drm_i915_private *i915)`.

## Control flow
The header contains no runtime flow. Users call register during driver setup and unregister during teardown; the implementation provides the callback table to the switcheroo core.

## Dependencies
It has no heavy includes and only depends on the forward-declared i915 private type, keeping compile dependencies low.

## Integration points
Driver load/unload code includes this header to opt into hybrid graphics switching support.

## Risks
The header itself has minimal risk. The main contract risk is lifecycle ordering: unregister must match a successful registration while the underlying DRM/PCI device is still valid.

## Test/build signals
Compilation checks function visibility. Runtime validation occurs through the implementation’s switcheroo registration and hybrid GPU switch behavior.
