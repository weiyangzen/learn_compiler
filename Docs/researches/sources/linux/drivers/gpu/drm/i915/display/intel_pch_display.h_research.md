# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pch_display.h

## Purpose
This header declares PCH transcoder, FDI/PCH enable-disable, readout, and M/N helper interfaces, with no-op stubs when the i915 display implementation is not built.

## Important APIs/Data Structures
It declares PCH transcoder support checks, CRTC-to-PCH-transcoder mapping, ILK and LPT PCH enable/disable/readout functions, PCH transcoder M/N getters, and `intel_pch_sanitize()`. It forward declares pipe, atomic state, CRTC, CRTC state, display, and link M/N structures.

## Control Flow
The header has conditional compile-time flow: under `I915` it declares real functions; otherwise it provides inline stubs returning false/zero or doing nothing.

## Dependencies
It includes Linux types and relies on opaque Intel display structures. Consumers can call the APIs without pulling in the implementation's register dependencies.

## Integration Points
This header is used by modeset setup, platform enable/disable code, and pipe config readout for PCH-connected outputs.

## Risks
The fallback `intel_crtc_pch_transcoder()` stub returns `int` while the real declaration returns `enum pipe`; callers in non-I915 builds must tolerate this minimal behavior. Stubs can hide accidental calls in unsupported builds.

## Test/Build Signals
Build both `I915` and non-`I915` configurations to catch signature drift. Runtime signals are from `intel_pch_display.c`.
