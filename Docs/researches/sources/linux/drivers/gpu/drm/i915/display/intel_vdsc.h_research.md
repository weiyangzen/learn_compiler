# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vdsc.h

## Purpose

`intel_vdsc.h` is the public i915 display interface for DSC/VDSC support. It exposes DSC capability, parameter computation, hardware programming, link PPS emission, state readout, debug dumping, CDCLK, and prefill helpers to the rest of the display driver.

## Important APIs/Data Structures

- Capability and topology helpers: `intel_dsc_source_support()`, `intel_dsc_line_slice_count()`, and `intel_dsc_get_slice_config()`.
- Atomic/config helpers: `intel_dsc_compute_params()`, `intel_dsc_enable_on_crtc()`, and `intel_dsc_enabled_on_link()`.
- Hardware control: `intel_uncompressed_joiner_enable()`, `intel_dsc_enable()`, `intel_dsc_disable()`, and `intel_dsc_get_config()`.
- Power and instance helpers: `intel_dsc_power_domain()` and `intel_dsc_get_num_vdsc_instances()`.
- Link transport helpers: `intel_dsc_dsi_pps_write()`, `intel_dsc_dp_pps_write()`, and `intel_dsc_su_et_parameters_configure()`.
- Diagnostics and constraints: `intel_vdsc_state_dump()`, `intel_vdsc_min_cdclk()`, `intel_vdsc_prefill_lines()`, and `intel_dsc_get_pixel_rate_with_dsc_bubbles()`.

## Control Flow

The header does not implement control flow, but it defines the expected DSC lifecycle. Callers first test source support and choose slice topology, compute DSC parameters during atomic check, mark link compression enabled when the encoder accepts DSC, program DSC/register state during commit, emit transport PPS payloads through DP or DSI paths, and later read or dump hardware state.

## Dependencies

The header uses Linux integer types and forward declarations for DRM printer, transcoders, CRTC/display/encoder objects, DSB batches, and DSC slice config. It depends on callers including richer type definitions where needed. The function returning `enum intel_display_power_domain` depends on the display power-domain enum being visible at the call site.

## Integration Points

This header is included by display modeset, encoder, power, debug, CDCLK, prefill, and state-readout code. It is the contract between DSC implementation and DP/DSI encoders, joiner setup, atomic state calculation, and debug/state-dump paths.

## Risks

The prototype `intel_dsc_get_bigjoiner_secondary()` is declared here but is not defined in the listed `intel_vdsc.c` subset, so its implementation must come from another translation unit or the build will fail. Callers must distinguish `compression_enable` from `compression_enabled_on_link`; the API includes a warning helper because stale state can otherwise make software believe DSC is active without link support.

## Test/Build Signals

Build coverage should confirm all declarations have matching definitions and compatible parameter types. Runtime signals include successful atomic check/commit paths for DSC, DP/DSI PPS emission, state readout through `intel_dsc_get_config()`, and debug output through `intel_vdsc_state_dump()`.
