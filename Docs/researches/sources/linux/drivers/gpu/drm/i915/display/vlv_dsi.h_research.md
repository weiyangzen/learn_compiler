# Research: sources/linux/drivers/gpu/drm/i915/display/vlv_dsi.h

## Purpose
`vlv_dsi.h` is the public declaration header for the VLV/CHV/BXT/GLK DSI encoder implementation. It exposes only the functions needed by the broader display stack and provides no-op fallbacks when the i915 build guard is absent.

## Important APIs/Data Structures
- `vlv_dsi_wait_for_fifo_empty(struct intel_dsi *, enum port)` waits for DSI control/data FIFOs to drain.
- `vlv_dsi_min_cdclk(const struct intel_crtc_state *)` returns DSI-specific minimum CDCLK requirements.
- `vlv_dsi_init(struct intel_display *)` probes VBT and registers the DSI encoder/connector.
- Forward declarations avoid pulling heavy display headers into all include sites.

## Control Flow
No control flow is implemented here except stub fallbacks under `#else`. When `I915` is defined, callers link to `vlv_dsi.c`; otherwise the functions compile away or return zero.

## Dependencies
- Uses forward-declared `enum port`, `struct intel_crtc_state`, `struct intel_display`, and `struct intel_dsi`.
- The real definitions live in i915 display headers and `vlv_dsi.c`.

## Integration Points
- Included by display initialization and modeset code that needs to invoke DSI setup or CDCLK constraints.
- Provides a small API boundary between generic display code and platform-specific DSI implementation.

## Risks
- Stub behavior can hide missing DSI support in non-i915 or partial builds; callers must understand that no-op stubs are intentional for those configurations.
- Any signature change must be mirrored in both the declaration and fallback definitions.

## Test/Build Signals
- Header correctness is validated by compiling i915 display files with and without the `I915` guard paths.
- Functional tests exercise the linked implementations in `vlv_dsi.c`.
