# Research: sources/linux/drivers/gpu/drm/i915/display/intel_alpm.h

## Purpose

`intel_alpm.h` declares the DisplayPort/eDP ALPM and LOBF interface used by the display, DP, PSR, and atomic modeset code.

## Important APIs and data structures

- Initialization and capability: `intel_alpm_init()`, `intel_alpm_aux_wake_supported()`, `intel_alpm_aux_less_wake_supported()`, and `intel_alpm_is_alpm_aux_less()`.
- Compute APIs: `intel_alpm_compute_params()`, `intel_alpm_lobf_compute_config()`, `intel_alpm_lobf_compute_config_late()`, and `intel_alpm_lobf_min_guardband()`.
- Source/sink programming: `intel_alpm_configure()`, `intel_alpm_port_configure()`, `intel_alpm_enable_sink()`, `intel_alpm_lobf_enable()`, `intel_alpm_lobf_disable()`, and `intel_alpm_disable()`.
- Diagnostics: `intel_alpm_lobf_debugfs_add()` and `intel_alpm_get_error()`.
- Forward declarations cover `intel_dp`, `intel_crtc_state`, `drm_connector_state`, `intel_connector`, `intel_atomic_state`, and `intel_crtc`.

## Control flow

The header itself has no control flow. It groups ALPM lifecycle into initialization, compute, configure, enable/disable, debugfs, and error-query phases implemented by `intel_alpm.c`.

## Dependencies

The header includes `<linux/types.h>` for `bool` and uses forward declarations to avoid pulling in DP and display state definitions.

## Integration points

This interface is used by DP/eDP modeset paths, PSR/Panel Replay code, VRR-related LOBF checks, debugfs setup, and sink error handling.

## Risks

- API users must call compute functions before programming functions so `crtc_state->alpm_state` contains valid timing values.
- Some APIs only have effects on display version 20+ or eDP; callers should not infer capability purely from function availability.

## Test/build signals

- Compile-time coverage confirms that ALPM call sites can use the interface with forward-declared types.
- Runtime behavior is validated through `intel_alpm.c` register/DPCD programming and debugfs status.
