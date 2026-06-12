# Research: sources/linux/drivers/gpu/drm/i915/display/intel_tv.h

## Purpose
Declares initialization for the integrated legacy TV encoder. It hides the implementation behind an `I915` guard and provides a no-op stub for builds without i915 TV support.

## Important APIs/Data Structures
- `intel_tv_init(struct intel_display *display)` initializes and registers the TV connector/encoder when supported.
- `struct intel_display` is forward declared.

## Control Flow
There is no runtime flow in the header. At compile time, `I915` builds call the implementation in `intel_tv.c`; non-`I915` builds compile an inline no-op.

## Dependencies
- Relies only on the forward declaration of `struct intel_display`.
- The real implementation depends on TV hardware presence checks, BIOS information, DRM connector setup, and TV register access.

## Integration Points
- Called by display output initialization code during i915 device setup.
- The stub allows shared display initialization code to compile even when legacy i915 TV output is not built.

## Risks
- Non-i915 builds silently skip TV initialization, which is intended but can hide accidental use if a platform unexpectedly requires this encoder.
- Prototype changes must stay synchronized with `intel_tv.c` and all initialization callers.

## Test/Build Signals
- Build both guarded paths to verify the real declaration and no-op stub compile.
- Legacy i915 platform initialization and connector enumeration provide runtime coverage of the real implementation.
