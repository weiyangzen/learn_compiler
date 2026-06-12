# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vblank.h

## Purpose
Declares the vblank, scanline, timing, and vblank-evasion interfaces shared by i915 display modeset, DRM vblank, and encoder code.

## Important APIs/Data Structures
- `struct intel_vblank_evade_ctx` stores the CRTC, forbidden scanline range, vblank start, and VLV/CHV DSI workaround flag for atomic update evasion.
- Mode timing helpers expose interlace-aware vertical display, vblank start/end, vtotal, and vblank delay.
- Counter/timestamp helpers expose vblank count and DRM timestamp integration.
- Scanline helpers expose current scanline, moving/stopped waits, active timing updates, scanline offset, pre-commit state selection, and vblank length.

## Control Flow
The header has no runtime flow. Its comments specify one important sequencing rule: `intel_vblank_evade()` must be called with the vblank interrupt already enabled. Callers first initialize `intel_vblank_evade_ctx` with old/new CRTC state, then wait through `intel_vblank_evade()` before sensitive register updates.

## Dependencies
- Includes `<linux/ktime.h>` and `<linux/types.h>`.
- Forward declares DRM and i915 display state types to keep include dependencies narrow.
- Function implementations depend on DRM vblank core, display register access, and CRTC timing state.

## Integration Points
- DRM vblank setup uses the exported counter and timestamp functions.
- Atomic commit/modeset code uses pre-commit CRTC state and vblank evasion helpers.
- Encoder and platform code use scanline waits and active timing updates when enabling, disabling, or changing timing modes.
- `intel_tv.c` and other encoder paths can influence behavior through mode flags consumed by the implementation.

## Risks
- Misordering `intel_vblank_evade_init()` and `intel_vblank_evade()`, or calling evade without vblank interrupts enabled, can cause missed waits or atomic update races.
- Callers must pass the correct old/new CRTC states; using new timings while hardware is still running old timings breaks scanline math.
- Timing helper results differ for interlaced modes, so direct use of raw `drm_display_mode` fields can diverge from this API.

## Test/Build Signals
- Compile coverage catches prototype drift and missing includes.
- Runtime coverage comes from DRM vblank timestamp tests, atomic modeset stress near vblank, VRR fastsets, interlaced modes, and scanline wait paths.
