# Research: sources/linux/drivers/gpu/drm/i915/display/intel_casf.c

## Purpose
`intel_casf.c` implements Content Adaptive Sharpness Filter support for LNL-era display hardware. CASF uses the second pipe scaler to apply an adaptive sharpening filter, including strength calculation, window-size selection, coefficient generation, LUT loading, hardware enable, strength update, readout, and disable.

## Important APIs and Data Structures
- `sharpness_lut[]` is the default 32-entry LUT programmed into the hardware sharpness LUT registers.
- `filtercoeff_1[]`, `filtercoeff_2[]`, and `filtercoeff_3[]` define 7-tap coefficient templates for 3x3, 5x5, and 7x7 filter sizes.
- `crtc_state->hw.casf_params` carries `casf_enable`, fixed-format `strength`, filter `win_size`, and scaler coefficient data.
- Public functions are `intel_casf_compute_config()`, `intel_casf_update_strength()`, `intel_casf_sharpness_get_config()`, `intel_casf_needs_scaler()`, `intel_casf_scaler_compute_config()`, `intel_casf_enable()`, and `intel_casf_disable()`.

## Control Flow
Atomic state calculation enters `intel_casf_compute_config()`. If CASF is unsupported or user sharpness is zero, it disables CASF state. Otherwise it rejects joiner configurations, clamps and offsets the user sharpness into the hardware's `(1.0 + strength)` 4.4 fixed format, computes the filter window from adjusted mode pixel count, and generates scaler coefficients.

Enable programming loads the LUT, writes 17 phases worth of 7-tap scaler coefficients to scaler ID 1, writes `SHARPNESS_CTL` with enable/strength/window size, and calls `skl_scaler_setup_casf()`. Strength-only updates modify the strength field and rewrite the scaler window-size register. Disable clears scaler control, scaler window position/size, and sharpness control. Readout checks `FILTER_EN` and reconstructs the CASF hardware state.

## Dependencies
This file depends on CASF register definitions, generic display register definitions, `intel_de` MMIO helpers, display/CRTC state types, DRM logging, and `skl_scaler.h` for scaler coefficient format and CASF scaler setup. It relies on `HAS_CASF(display)` and on CRTC state fields defined outside this file.

## Integration Points
CASF plugs into atomic CRTC configuration and scaler assignment. `intel_casf_needs_scaler()` advertises that CASF consumes a scaler, and `intel_casf_enable()` assumes scaler ID 1 is configured for CASF. The user-visible sharpness strength stored in CRTC uapi state is translated into hardware state here. Readout supports state reconstruction after boot or resume.

## Risks
CASF and pipe scaling conflict because CASF consumes the second pipe scaler. Joiner mode is explicitly unsupported. The coefficient writer warns if scaler ID 1 was not assigned, so scaler allocation must match CASF expectations. Strength conversion is bounded by 0xEF before adding 0x10; regressions here could write invalid hardware fixed-point values. Window-size thresholds are based only on total pixels, so mode-classification mistakes can alter filter quality.

## Test and Build Signals
Build signals include availability of `struct scaler_filter_coeff`, scaler constants, CASF state fields, and register macros. Runtime signals include `drm_dbg_kms()` for joiner rejection and warnings for invalid readout strength or missing second scaler. Validation should exercise sharpness off/on, strength updates without full modeset, 1080p/4K/above-4K window thresholds, scaler allocation conflicts, joiner rejection, and HW state readout after enable.
