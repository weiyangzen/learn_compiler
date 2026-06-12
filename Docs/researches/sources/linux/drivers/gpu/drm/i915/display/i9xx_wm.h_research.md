# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_wm.h

## Purpose

`i9xx_wm.h` declares the public interface for legacy i915 display watermark handling. It exposes CxSR control, ILK watermark sanitation, and platform watermark backend initialization to the rest of the display driver.

## Important APIs and data structures

- `bool ilk_disable_cxsr(struct intel_display *display)`: disables ILK low-power watermarks/CxSR-like behavior and reports whether anything changed.
- `void ilk_wm_sanitize(struct intel_display *display)`: recomputes and reprograms inherited atomic watermark state on supported pre-gen9 platforms.
- `bool intel_set_memory_cxsr(struct intel_display *display, bool enable)`: allows or disallows memory self-refresh/max-FIFO mode.
- `void i9xx_wm_init(struct intel_display *display)`: selects the platform-specific watermark function table.
- The header forward-declares `intel_display`, `intel_crtc_state`, and `intel_plane_state`; only `intel_display` is used by the visible prototypes in this header.

## Control flow

When `I915` is defined, callers bind to the implementations in `i9xx_wm.c`. Otherwise, static inline stubs return false or do nothing, allowing non-i915 builds to include the header without pulling in the implementation.

## Dependencies

The header only includes `<linux/types.h>` for `bool` and uses forward declarations to avoid exposing full display state definitions. Its implementation-side dependency is `i9xx_wm.c`.

## Integration points

This header is consumed by display initialization, atomic/modeset sequencing, and any code needing to temporarily block CxSR while programming plane state. The conditional stubs also make it part of a compile-time abstraction boundary around `I915`.

## Risks

- The `#ifdef I915` split means call sites must tolerate no-op behavior in non-i915 builds.
- Because this header hides implementation details, users must rely on the documented semantics of CxSR state rather than direct register behavior.

## Test/build signals

- Build checks should cover both `I915` and non-`I915` compilation paths.
- Runtime verification comes indirectly from watermark initialization, CxSR toggling, and sanitation paths implemented in `i9xx_wm.c`.
