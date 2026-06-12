# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vrr.h

## Purpose

`intel_vrr.h` declares the display driver's VRR interface. It exposes capability checks, atomic state computation, guardband/timing programming, push operations, DC balance hooks, readout, and safe-window helpers.

## Important APIs/Data Structures

- Connector capability helpers: `intel_vrr_is_capable()` and `intel_vrr_is_in_range()`.
- Atomic/modeset helpers: `intel_vrr_possible()`, `intel_vrr_check_modeset()`, `intel_vrr_compute_config()`, and `intel_vrr_compute_guardband()`.
- Commit helpers: `intel_vrr_set_transcoder_timings()`, `intel_vrr_enable()`, `intel_vrr_disable()`, `intel_vrr_transcoder_enable()`, `intel_vrr_transcoder_disable()`, and `intel_vrr_set_fixed_rr_timings()`.
- Push/DC balance helpers: `intel_vrr_send_push()`, `intel_vrr_check_push_sent()`, `intel_vrr_is_push_sent()`, `intel_vrr_dcb_increment_flip_count()`, and `intel_vrr_dcb_reset()`.
- Readout/query helpers include vtotal/vblank accessors, fixed-RR detection, `intel_vrr_get_config()`, safe-window helpers, and DCB vblank-start helpers.

## Control Flow

The header does not implement logic, but it defines the VRR lifecycle. Callers detect capability, compute VRR/fixed timing state during atomic check, compute guardbands after latency-sensitive state is known, program transcoder timings before enabling the transcoder, enable VRR/DCB at the appropriate commit stage, use push helpers around delayed vblank updates, and read state back during hardware state reconstruction.

## Dependencies

It forward-declares DRM connector state, i915 atomic/connector/CRTC/display objects, and DSB batches. Implementations depend on the VRR fields embedded in `struct intel_crtc_state` and on hardware register definitions from `intel_vrr_regs.h`.

## Integration Points

Display atomic check, modeset sequencing, page-flip handling, PSR, DMC DC balance, and state readout code include this header. The vblank-safe-window accessors provide timing boundaries to code that must schedule updates relative to VRR-delayed vblank.

## Risks

The broad API surface means state ordering matters: callers must not enable or push VRR before `intel_vrr_compute_config()` and `intel_vrr_compute_guardband()` have populated `crtc_state->vrr`. DCB helper return values can be negative error codes for unavailable live adjustments, so consumers must handle them. Fixed-RR use of the VRR timing generator is distinct from actual VRR and must be tested separately.

## Test/Build Signals

Build should verify all declarations match `intel_vrr.c`. Runtime signals include capability detection on DP/eDP, successful property toggles, correct transcoder programming, push-send polling, DCB flip counter updates, and state readout through `intel_vrr_get_config()`.
