# Research: sources/linux/drivers/gpu/drm/i915/display/intel_atomic.h

## Purpose

`intel_atomic.h` declares i915 display atomic helper APIs for digital connector properties, modeset detection, connector/CRTC state access, CRTC state lifecycle, and Intel atomic state lifecycle.

## Important APIs and data structures

- Connector property and check hooks: `intel_digital_connector_atomic_get_property()`, `intel_digital_connector_atomic_set_property()`, and `intel_digital_connector_atomic_check()`.
- Connector state helpers: `intel_digital_connector_duplicate_state()`, `intel_connector_needs_modeset()`, and `intel_atomic_get_digital_connector_state()`.
- CRTC state lifecycle: `intel_crtc_duplicate_state()`, `intel_crtc_destroy_state()`, and `intel_crtc_free_hw_state()`.
- Atomic state lifecycle: `intel_atomic_state_alloc()`, `intel_atomic_state_free()`, and `intel_atomic_state_clear()`.
- Typed CRTC accessor: `intel_atomic_get_crtc_state()`.
- Forward declarations cover DRM and Intel display state objects without including their full definitions.

## Control flow

The header has no executable control flow. It presents the function set implemented in `intel_atomic.c` so DRM callback tables and i915 display code can share a consistent atomic-state API.

## Dependencies

The header includes `<linux/types.h>` for integer and boolean types. Full definitions are supplied by implementation files and call sites as needed.

## Integration points

This is a central interface for DRM connector callbacks, CRTC function tables, atomic check/commit code, watermark sanitation, DP tunnel handling, HDCP checks, and global state management.

## Risks

- These functions manage object ownership and reference lifetimes; callers must use the matching lifecycle helpers.
- Typed accessors return error pointers where applicable, so call sites must preserve `IS_ERR()` handling.

## Test/build signals

- Compile-time coverage validates prototypes across many display modules.
- Runtime behavior is covered by the implementation in `intel_atomic.c` through atomic modeset, connector property, CRTC state, and global state tests.
