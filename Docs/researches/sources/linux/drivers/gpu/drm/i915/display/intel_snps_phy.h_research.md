# Research: sources/linux/drivers/gpu/drm/i915/display/intel_snps_phy.h

## Purpose

`intel_snps_phy.h` declares the Synopsys PHY and MPLLB interface used by i915 display modeset, training, PSR, and verification code. It is the public header for the implementation in `intel_snps_phy.c`.

## Important APIs/data structures

- PHY helpers: `intel_snps_phy_wait_for_calibration()`, `intel_snps_phy_update_psr_power_state()`, and `intel_snps_phy_set_signal_levels()`.
- MPLLB state management: `intel_mpllb_calc_state()`, `intel_mpllb_enable()`, `intel_mpllb_disable()`, `intel_mpllb_readout_hw_state()`, `intel_mpllb_calc_port_clock()`, and `intel_mpllb_state_verify()`.
- Forward declarations cover `enum phy`, atomic/CRTC/encoder/display types, CRTC state, and `struct intel_mpllb_state`.

## Control flow

The header has no executable logic. It exposes functions that are called during display initialization/calibration, atomic modeset state calculation, encoder enable/disable, hardware state readout, signal-level programming, PSR updates, and post-modeset state verification.

## Dependencies

The header directly includes only `<linux/types.h>` and forward-declares all i915 display structures it references. This keeps include dependencies low for display modules that only need SNPS PHY function declarations.

## Integration points

- Display init code can call calibration waiting before enabling outputs.
- Encoder and CRTC modeset paths use the MPLLB calculation and enable/disable APIs.
- Link training and output programming use the signal-level API.
- Atomic verification code can call the MPLLB state verifier after commits.
- PSR code uses the power-state update API for SNPS encoders.

## Risks

- The API assumes callers pass SNPS-capable encoders/PHYs where required; some implementations defensively return for non-SNPS encoders, but not every function can validate all caller assumptions.
- `intel_mpllb_calc_state()` returns errors, while enable/readout functions assume state was already computed correctly.
- `intel_mpllb_calc_port_clock()` depends on register fields being encoded as expected by the implementation and is not a generic PLL decoder.

## Test/build signals

Build signals include successful inclusion from multiple display modules without circular dependencies and matching function signatures with `intel_snps_phy.c`. Runtime signals include successful calibration waits, PLL programming, port-clock readout, and verification warnings only when hardware state truly diverges.
