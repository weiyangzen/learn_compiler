# Research: sources/linux/drivers/gpu/drm/i915/display/intel_alpm.c

## Purpose

`intel_alpm.c` implements DisplayPort/eDP ALPM support, including AUX wake, AUX-less wake, Panel Replay ALPM interaction, Link Off Between Frames (LOBF), port LFPS programming, sink DPCD programming, debugfs controls, and error handling.

## Important APIs and data structures

- Capability helpers: `intel_alpm_aux_wake_supported()`, `intel_alpm_aux_less_wake_supported()`, and `intel_alpm_is_alpm_aux_less()`.
- Computation APIs: `intel_alpm_compute_params()`, `intel_alpm_lobf_compute_config()`, `intel_alpm_lobf_compute_config_late()`, and `intel_alpm_lobf_min_guardband()`.
- Programming APIs: `intel_alpm_configure()`, `intel_alpm_port_configure()`, `intel_alpm_enable_sink()`, `intel_alpm_lobf_enable()`, `intel_alpm_lobf_disable()`, `intel_alpm_disable()`, and `intel_alpm_get_error()`.
- Debug hooks: `intel_alpm_lobf_debugfs_add()`, `i915_edp_lobf_info_show()`, and `i915_edp_lobf_debug_{get,set}()`.
- State flows through `intel_dp->alpm`, `intel_dp->alpm_dpcd`, and `crtc_state->alpm_state`.

## Control flow

- `intel_alpm_init()` initializes the per-DP ALPM mutex.
- Parameter computation converts link timing, precharge, preamble, PHY wake, fast wake, IO wake, LFPS, silence period, and AUX-less wake formulas into scanline/register values. Lunar Lake/display version 20+ paths add ALPM entry check and AUX-less-specific parameters.
- `intel_alpm_lobf_compute_config()` gates LOBF on debug flags, sink error state, eDP, display version, Adaptive Sync SDP support, PSR absence, fixed VRR conditions, ALPM capability, and successful ALPM parameter computation. The late computation then disables LOBF if vblank/window timing cannot cover wake latency.
- `intel_alpm_configure()` calls the display-version-specific ALPM register writer and stores the active transcoder. `intel_alpm_port_configure()` separately programs per-port AUX-less silence/LFPS timing registers.
- `intel_alpm_lobf_enable()` programs the sink DPCD and source registers for eDP encoders in the CRTC state encoder mask; disable paths clear source ALPM/LOBF bits.
- `intel_alpm_get_error()` reads `DP_RECEIVER_ALPM_STATUS`, logs/clears lock timeout errors, and reports error state to callers.

## Dependencies

The file depends on debugfs, DRM logging, Intel CRTC/display types, DP/AUX helpers, PSR, PSR/ALPM registers, and VRR helpers. Sink communication uses DPCD reads/writes through `drm_dp_dpcd_*`.

## Integration points

- PSR and Panel Replay decide when ALPM is needed and whether AUX-less mode is required.
- VRR fixed-refresh checks are part of LOBF eligibility.
- Atomic CRTC state stores computed ALPM timing and LOBF flags for later source/sink programming.
- Debugfs files under eDP connectors expose LOBF status and a debug disable switch.
- Register programming uses source registers `ALPM_CTL`, `PR_ALPM_CTL`, `PORT_ALPM_CTL`, and `PORT_ALPM_LFPS_CTL`; sink programming uses DP receiver ALPM DPCD registers.

## Risks

- Timing calculations mix units: microseconds, nanoseconds, scanlines, link symbol clocks, and 10 kbit/s port clock units. Unit regressions can create invalid wake timings.
- The late LOBF path contains a FIXME about choosing between IO wake and AUX-less wake; current max/conditional behavior may be conservative or mismatched.
- ALPM/LOBF programming is display-version gated; missing gates could touch unsupported registers.
- Sink lock timeout errors are sticky enough to affect future eligibility and must be cleared via DPCD write.
- Source register programming is protected by `intel_dp->alpm.lock`; new paths must preserve locking.

## Test/build signals

- Compile coverage needs DP, PSR, VRR, debugfs, and ALPM register definitions.
- Runtime signals include debug logs for LOBF enable/disable, ALPM disable, ALPM lock timeout, DPCD read failures, and debugfs status output.
- Validation should cover eDP with AUX wake, AUX-less wake, Panel Replay, LOBF, fixed/non-fixed VRR, debug disable, safest params, and ALPM sink error recovery.
