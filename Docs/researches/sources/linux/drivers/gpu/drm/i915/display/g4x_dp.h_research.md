# Research: sources/linux/drivers/gpu/drm/i915/display/g4x_dp.h

## Purpose
This header declares the public G4x/VLV/CHV DisplayPort entry points used outside `g4x_dp.c`. It also provides no-op stubs when the i915 display implementation is not built.

## Important APIs and Data Structures
- `vlv_get_dpll(struct intel_display *display)` exposes VLV/CHV DPLL defaults.
- `g4x_dp_port_enabled(struct intel_display *display, i915_reg_t dp_reg, enum port port, enum pipe *pipe)` exposes DP hardware-state readout.
- `g4x_dp_init(struct intel_display *display, i915_reg_t output_reg, enum port port)` exposes encoder/connector initialization.
- Forward declarations cover `enum pipe`, `enum port`, `struct intel_display`, `struct intel_dp`, `struct intel_encoder`, and `struct intel_crtc_state`.

## Control Flow
- Under `#ifdef I915`, consumers link to the real functions in `g4x_dp.c`.
- Without `I915`, inline stubs return `NULL` or `false`, allowing code that references the API to compile without registering real DP encoders.

## Dependencies
- Includes `<linux/types.h>` for `bool` and common kernel types.
- Includes `i915_reg_defs.h` for `i915_reg_t`.
- Depends on the type declarations and implementations in display code at link time when `I915` is defined.

## Integration Points
- Display initialization code can call `g4x_dp_init()` for supported ports.
- Hardware readout code can call `g4x_dp_port_enabled()` to determine active pipe ownership.
- VLV clock selection code can call `vlv_get_dpll()`.

## Risks
- Stub signatures use `int port` instead of `enum port`, matching common C compatibility but requiring care if prototypes evolve.
- Consumers must handle `false`/`NULL` from stubs when built outside i915.
- Header declarations must stay synchronized with `g4x_dp.c`; mismatches would fail compilation only for relevant build configurations.

## Test and Build Signals
- Compile with `I915` defined validates the external declarations against `g4x_dp.c`.
- Compile without `I915` validates that fallback stubs keep dependent code buildable.
- There are no runtime signals in this header itself.
