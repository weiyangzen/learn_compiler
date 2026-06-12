# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vrr.c

## Purpose

`intel_vrr.c` implements Variable Refresh Rate (VRR), fixed-refresh operation through the VRR timing generator, limited CMRR plumbing, adaptive-sync SDP timing, trans-push handling, optimized guardbands, and DC balance support for i915 display pipelines.

## Important APIs/Data Structures

- Capability/config APIs: `intel_vrr_is_capable()`, `intel_vrr_is_in_range()`, `intel_vrr_check_modeset()`, `intel_vrr_compute_config()`, and `intel_vrr_compute_guardband()`.
- Programming APIs: `intel_vrr_set_transcoder_timings()`, `intel_vrr_enable()`, `intel_vrr_disable()`, `intel_vrr_transcoder_enable()`, `intel_vrr_transcoder_disable()`, and `intel_vrr_set_fixed_rr_timings()`.
- Push/DCB/readout APIs: `intel_vrr_send_push()`, `intel_vrr_check_push_sent()`, `intel_vrr_dcb_increment_flip_count()`, `intel_vrr_dcb_reset()`, `intel_vrr_get_config()`, and DCB vblank-start helpers.
- State lives in `crtc_state->vrr`, `crtc_state->cmrr`, and `crtc->dc_balance`.

## Control Flow

VRR eligibility begins with connector capability checks: platform support, DP/eDP connector type, no MST, eDP VBT opt-in, DPCD ignore-MSA support, and a useful EDID monitor range. Atomic config records whether the adjusted mode is in range, disables true VRR for joiner pipes, computes `vmin`, `vmax`, `flipline`, optional LRR updates, AS SDP vsync offsets, and optional DC balance parameters.

Guardband computation either uses optimized prefill/PSR/SDP/ALPM constraints or a full-vblank fallback, then clamps to hardware and vblank limits. Programming writes fixed timings first, CMRR registers if enabled, VRR control bits, AS SDP transmission lines, push registers, and DC balance registers. Disable reverses timing-generator and DC balance state and restores fixed-refresh timings. Readout reconstructs guardband, vmin/vmax/flipline, CMRR values, AS SDP offsets, and DC balance state from registers.

## Dependencies

The file depends on DP/eDP helpers, DPCD/EDID display info, PSR, ALPM, DMC DC balance hooks, DSB writes/polls, watermark latency, prefill calculations, CRTC timing helpers, display register helpers, and `intel_vrr_regs.h`.

## Integration Points

Atomic modeset code calls config, guardband, and modeset-change helpers. Transcoder enable/disable code programs VRR timing generator state. Page-flip paths use trans-push and DCB flip counts. PSR can use trans-push frame-change support. State readout and fastset logic rely on `intel_vrr_get_config()` and vblank safe-window helpers.

## Risks

The code has platform-specific timing offsets for ICL/TGL versus Xe_LPD+, and off-by-one errors directly affect vtotal and latch points. Optimized guardbands depend on watermark, SAGV, PSR, SDP, and ALPM latency estimates. True VRR is disabled for joiner pipes pending sequencing work. CMRR has an unconditional disabled path in `is_cmrr_frac_required()`. DC balance is limited to selected pipes and requires coordinated DMC events plus live/transcoder registers.

## Test/Build Signals

Build signals include all register and DMC/DP/PSR helper references resolving. Runtime tests should cover DP/eDP VRR capability detection, toggling the DRM VRR property causing modesets, fixed-refresh timing-generator paths, optimized guardband validation, trans-push completion, PSR frame-change pushes, DC balance enable/disable on supported pipes, state readout matching programmed values, and no underruns around vmin/vmax transitions.
