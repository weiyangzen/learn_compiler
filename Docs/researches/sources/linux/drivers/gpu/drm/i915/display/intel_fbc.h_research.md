# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbc.h

## Purpose
Declares the public FBC interface used by i915 display code. It hides the private `struct intel_fbc` implementation and exposes lifecycle, atomic, frontbuffer, underrun, debugfs, and dirty-rectangle entry points.

## Important APIs/Data Structures
- `enum intel_fbc_id` names available FBC instances: `INTEL_FBC_A`, `INTEL_FBC_B`, and `I915_MAX_FBCS`.
- Forward declarations keep dependencies light for `intel_atomic_state`, `intel_crtc`, `intel_crtc_state`, `intel_display`, `intel_dsb`, `intel_fbc`, `intel_plane`, and `intel_plane_state`.
- Prototypes cover atomic check/update, CDCLK requirement, init/cleanup/sanitize, disable, invalidate/flush, plane association, FIFO-underrun handling/debug, debugfs, dirty rect preparation/update, and pixel normalizer requirements.

## Control Flow
The header itself has no runtime control flow. It defines the call graph contract: atomic code checks eligibility, pre/post update brackets plane programming, update enables or disables FBC, frontbuffer code invalidates/flushes, underrun code disables FBC on underrun, and init/cleanup manage instances.

## Dependencies
Depends only on Linux types and forward-declared i915 display objects. It references `enum fb_op_origin` from frontbuffer tracking by declaration rather than inclusion.

## Integration Points
Included by display atomic code, frontbuffer tracking, FIFO underrun handling, plane setup, debugfs registration, and modules that need `intel_fbc_need_pixel_normalizer()` when validating pixel formats.

## Risks
Because this header is the ABI inside the display driver, changes to function signatures ripple through modeset, frontbuffer, and IRQ paths. The opaque `struct intel_fbc` helps contain private state, but consumers must still obey expected ordering around pre/update/post and underrun reset.

## Test/Build Signals
Compile failures in i915 display code quickly expose signature mismatches. Runtime validation is indirect through FBC status debugfs, atomic modeset tests, frontbuffer write tests, and underrun paths that include this interface.
