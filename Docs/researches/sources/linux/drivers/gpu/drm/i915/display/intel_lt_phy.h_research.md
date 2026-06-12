# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lt_phy.h

## Purpose
Declares the LT PHY PLL, signal-level, readout, and verification API.

## Important APIs and Data Structures
Forward-declares DRM printer, display, encoder, CRTC, DPLL, DPLL hardware state, and `struct intel_lt_phy_pll_state`. Exports PLL enable/disable, state calculation, TBT state calculation/readout, port-clock calculation, HDMI state calculation, signal level programming, hardware-state dump/compare/readout, Xe3PLPD wrappers, and PLL verification.

## Control Flow
DPLL and encoder code calculate a PLL state, enable it during modeset, program signal levels during link training or enable, read back state for verification, and disable it on teardown. TBT mode has special state/readout paths.

## Dependencies
Header-level dependency is Linux types. Concrete state layout comes from DPLL manager headers included by users that need the struct definition.

## Integration Points
Used by DPLL manager, encoder enable/disable paths, and debug/state verification code.

## Risks
Several functions accept opaque forward-declared PLL state pointers; users must include the defining header before allocating or dereferencing the state. TBT wrappers must be paired with the correct encoder mode.

## Test and Build Signals
Compile all DPLL manager and encoder users, and verify DP/eDP/HDMI/TBT modes all resolve the same prototypes.
