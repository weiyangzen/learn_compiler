# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crtc.h

## Purpose
`intel_crtc.h` declares the core i915 CRTC helper interface, including timing conversions, vblank event handling, CRTC initialization/state allocation, pipe update bracketing, lookup helpers, change predicates, and bandwidth helpers.

## Important APIs/Data Structures
- `VBLANK_EVASION_TIME_US` is 250 with lock proving and 100 otherwise.
- Timing helpers: `intel_usecs_to_scanlines()` and `intel_scanlines_to_usecs()`.
- Vblank/event helpers: `intel_crtc_arm_vblank_event()`, `intel_crtc_prepare_vblank_event()`, `intel_crtc_max_vblank_count()`, `intel_crtc_get_vblank_counter()`, `intel_crtc_vblank_on()`, and `intel_crtc_vblank_off()`.
- Lifecycle helpers: `intel_crtc_init()`, `intel_crtc_state_alloc()`, and `intel_crtc_state_reset()`.
- Update helpers: `intel_pipe_update_start()`, `intel_pipe_update_end()`, and `intel_wait_for_vblank_workers()`.
- Lookup/wait helpers: `intel_first_crtc()`, `intel_crtc_for_pipe()`, `intel_wait_for_vblank_if_active()`, and `intel_crtc_wait_for_next_vblank()`.
- Change and bandwidth helpers expose enable/active changed checks and active-plane/data-rate/min-cdclk calculations.

## Control Flow
- Display init calls `intel_crtc_init()` to create all pipe CRTCs.
- Atomic commit code calls start/end update helpers around register programming and later waits for vblank workers if scheduled.
- Modeset/commit/readback paths use lookup and vblank helpers to synchronize with hardware.
- Bandwidth calculations use CRTC state fields populated by plane and modeset checks.

## Dependencies
- Includes `<linux/types.h>` and forward declares DRM/i915 types.
- The header assumes implementation files include concrete definitions for display modes, CRTC state, pending events, atomic state, and file/device objects.

## Integration Points
- Used across display modeset, plane, color, encoder, IRQ, and ioctl paths.
- The vblank evasion constant controls critical timing used by `intel_pipe_update_start/end()`.

## Risks
- Callers must pair `intel_pipe_update_start()` and `intel_pipe_update_end()` correctly or interrupts/PSR locking and event delivery can break.
- Some helpers require active CRTCs or valid CRTC state; misuse can return zero counters or dereference state unexpectedly.
- Timing conversion helpers include paranoia fallbacks but still depend on sane adjusted modes.

## Test/Build Signals
- Compile-time coverage catches prototype drift.
- Runtime validation should include atomic updates, vblank event delivery, pipe lookup, vblank wait behavior, and bandwidth calculations.
