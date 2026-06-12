# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crt.h

## Purpose
`intel_crt.h` declares the i915 CRT helper interface and provides stubs when the `I915` build condition is not enabled.

## Important APIs/Data Structures
- Declares `intel_crt_port_enabled()`, `intel_crt_init()`, and `intel_crt_reset()` for I915 builds.
- Provides inline no-op or false-return stubs for non-I915 builds.
- Includes `i915_reg_defs.h` for `i915_reg_t`.
- Forward declares `enum pipe`, `struct drm_encoder`, and `struct intel_display`.

## Control Flow
- Display initialization calls `intel_crt_init()` when CRT support may be present.
- Hardware readout paths call `intel_crt_port_enabled()` to read ADPA state and pipe selection.
- Encoder reset paths call `intel_crt_reset()`.
- In non-I915 builds these calls compile away without registering CRT behavior.

## Dependencies
- Depends on `I915` preprocessor configuration to select real declarations versus stubs.
- Real implementation depends on `intel_crt.c` and the broader display subsystem.

## Integration Points
- Used by display initialization and legacy analog output readback.
- The stubs allow shared display code to compile without hard requiring CRT implementation.

## Risks
- Callers in non-I915 contexts get silent no-op behavior, so feature detection must not rely solely on successful calls.
- `intel_crt_port_enabled()` requires the correct ADPA register for the platform.

## Test/Build Signals
- Build matrix should include I915 and non-I915 configurations to verify both declaration paths.
- Runtime tests should validate ADPA pipe readback and reset effects on systems with CRT hardware.
