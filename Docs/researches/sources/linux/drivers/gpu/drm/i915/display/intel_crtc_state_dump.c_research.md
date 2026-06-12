# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crtc_state_dump.c

## Purpose
This file implements KMS debug dumping for `struct intel_crtc_state` and the plane states attached to a CRTC in an atomic state. It formats pipe enablement, output routing, link M/N values, infoframes, audio ELD, VRR, modes, scaling, pfit, color pipeline, DSC, CASF, and plane framebuffer details into DRM debug output.

## Important APIs and Data Structures
- `intel_crtc_state_dump()` is the main entry point and emits the CRTC state only when `DRM_UT_KMS` debugging is enabled.
- `intel_output_format_name()` maps `enum intel_output_format` to stable debug strings.
- `intel_dump_crtc_timings()`, `intel_dump_m_n_config()`, `intel_dump_infoframe()`, `intel_dump_plane_state()`, `ilk_dump_csc()`, and `vlv_dump_csc()` are local formatting helpers.
- The key inputs are `struct intel_crtc_state`, `struct intel_atomic_state`, `struct drm_printer`, `struct drm_display_mode`, `struct intel_link_m_n`, `union hdmi_infoframe`, and `struct intel_plane_state`.

## Control Flow
- `intel_crtc_state_dump()` exits immediately unless KMS debug is enabled, then creates a `drm_dbg_printer()`.
- It always prints CRTC enablement and context, but skips the detailed pipe dump when `pipe_config->hw.enable` is false.
- For enabled pipes, it serializes output type bitmasks, output/sink formats, transcoder relationships, joiner/splitter state, FDI/DP link M/N values, DP features, audio/infoframe data, ELD, scanline offsets, latency values, VRR state, requested/adjusted/pipe modes, source rectangle, clocks, scalers, panel fitting, IPS/DRRS, DPLL state, color state, CSC matrices, DSC state, and CASF parameters.
- If an atomic state was supplied, the `dump_planes` block walks new plane states and prints only planes belonging to the dumped CRTC pipe.

## Dependencies
- Uses DRM helpers for EDID/ELD, HDMI infoframe logging, DP SDP logging, mode/rect formatting, and debug printers.
- Depends on i915 display state types and helpers from `intel_display_core.h`, `intel_display_types.h`, `intel_hdmi.h`, `intel_vblank.h`, `intel_vdsc.h`, and `intel_vrr.h`.
- Relies on `intel_dpll_dump_hw_state()`, `intel_vdsc_state_dump()`, `intel_crtc_scanline_offset()`, VRR calculation helpers, and plane-state iteration macros provided elsewhere in the display stack.

## Integration Points
- Called by modeset/atomic debugging paths to explain the software CRTC state used for validation, commit, or readout comparison.
- `intel_output_format_name()` is exported through the matching header for other display code that wants the same output-format naming.
- Plane dumping integrates with atomic state iteration through `for_each_new_intel_plane_in_state()`.
- Infoframe and ELD logging connects HDMI/DP packet state to generic DRM diagnostics.

## Risks
- This is diagnostic-only code, but it touches many state fields; stale formatting can mislead debugging if new fields are added elsewhere without updating this dump.
- `snprintf_output_types()` warns if unknown output type bits remain, so new output enums require extending `output_type_str`.
- Infoframe logging is gated by KMS debug and will not reveal packet details unless the debug category is active.
- The report assumes supplied `pipe_config` and atomic state objects are internally valid; malformed state could produce misleading output rather than validation errors.

## Test and Build Signals
- Build signal is successful compilation with the declarations in `intel_crtc_state_dump.h` and all referenced state fields available.
- Runtime signal is KMS debug output after enabling DRM KMS debug; disabled debug should produce no dump.
- Useful validation scenarios include DP, HDMI, audio, PSR/selective fetch, VRR, DSC, joiner/splitter, color-management, and plane-visible/NOFB modesets.
- New output formats or output types should be checked by confirming `intel_output_format_name()` and output-type string formatting still produce meaningful names.
