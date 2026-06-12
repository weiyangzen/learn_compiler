# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/i915_gtt_view_types.h

## Purpose
This compatibility header exposes i915 GTT view type definitions to Xe display code while overriding the partial-view constant.

## Important APIs/data structures
- It includes `../../i915/i915_gtt_view_types.h`.
- It defines `I915_GTT_VIEW_PARTIAL` as `I915_GTT_VIEW_NORMAL`.

## Control flow
There is no executable control flow. The preprocessor aliases partial views to normal views for Xe display compatibility.

## Dependencies
The header depends on the adjacent i915 header being available in the kernel source tree and on its enum/type names remaining compatible.

## Integration points
Xe framebuffer pinning and display plane code use `struct i915_gtt_view` and related i915 display view types while implementing the actual mapping with Xe BO and GGTT helpers.

## Risks
Aliasing partial views to normal views means callers expecting true partial mappings will not get distinct behavior in Xe. Any upstream i915 header change can affect Xe builds through this pass-through include.

## Test/build signals
Build coverage is display code using GTT view types. Runtime signals are correct framebuffer pinning for normal, remapped, and rotated views; partial-view-specific behavior would need explicit testing if introduced.
