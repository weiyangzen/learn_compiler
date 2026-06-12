# Research: sources/linux/drivers/gpu/drm/i915/display/intel_casf.h

## Purpose
`intel_casf.h` declares the public CASF interface for display atomic and commit code. It hides implementation details while exposing configuration, scaler, enable/disable, strength-update, and readout entry points.

## Important APIs and Data Structures
- The only data structure named here is the forward-declared `struct intel_crtc_state`; all CASF state is carried through it.
- `intel_casf_compute_config()` computes CASF state from user sharpness and mode information.
- `intel_casf_scaler_compute_config()` derives scaler coefficients for the chosen filter window.
- `intel_casf_needs_scaler()` tells the scaler allocator whether CASF consumes a scaler.
- `intel_casf_enable()`, `intel_casf_disable()`, `intel_casf_update_strength()`, and `intel_casf_sharpness_get_config()` are commit/readout helpers.

## Control Flow
Atomic check code calls the compute helpers before commit. Commit code enables or disables CASF according to computed CRTC state and can use `intel_casf_update_strength()` for strength-only changes. Hardware state readout calls `intel_casf_sharpness_get_config()`.

## Dependencies
The header depends on `<linux/types.h>` for `bool` and on display code that defines `struct intel_crtc_state`. It is paired with `intel_casf.c` and CASF register definitions in `intel_casf_regs.h`.

## Integration Points
The declarations are intended for CRTC atomic state calculation, scaler allocation, modeset commit programming, and hardware-state readout. They connect user sharpness state to scaler and sharpness-register programming.

## Risks
The interface assumes callers pass a CRTC state whose `hw.casf_params`, `uapi.sharpness_strength`, scaler state, and CRTC pointer are initialized. Calling enable before scaler assignment or coefficient computation can leave hardware with invalid coefficients or trigger warnings.

## Test and Build Signals
Build failures expose signature drift between CASF implementation and callers. Runtime validation is through CASF atomic checks, scaler requirement handling, enable/disable paths, strength-only updates, and readout consistency.
