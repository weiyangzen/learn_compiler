# Research: sources/linux/drivers/gpu/drm/i915/display/intel_crtc.c

## Purpose
`intel_crtc.c` implements core i915 CRTC object allocation, pipe lookup, vblank management, pipe update bracketing, vblank workers, CRTC initialization, pipe ordering, vblank event handling, scanline/time conversion, and simple bandwidth helper calculations.

## Important APIs/Data Structures
- Lookup/wait APIs: `intel_first_crtc()`, `intel_crtc_for_pipe()`, `intel_crtc_wait_for_next_vblank()`, and `intel_wait_for_vblank_if_active()`.
- Vblank APIs: `intel_crtc_get_vblank_counter()`, `intel_crtc_max_vblank_count()`, `intel_crtc_vblank_on()`, and `intel_crtc_vblank_off()`.
- State/lifetime APIs: `intel_crtc_state_alloc()`, `intel_crtc_state_reset()`, `intel_crtc_init()`, and the static alloc/free/destroy helpers.
- Atomic update APIs: `intel_pipe_update_start()`, `intel_pipe_update_end()`, `intel_wait_for_vblank_workers()`, `intel_crtc_arm_vblank_event()`, and `intel_crtc_prepare_vblank_event()`.
- Change/bandwidth helpers: enable/active changed predicates, `intel_crtc_bw_num_active_planes()`, `intel_crtc_bw_data_rate()`, and `intel_crtc_bw_min_cdclk()`.
- Generation-specific `drm_crtc_funcs` tables select vblank counter and interrupt hooks for BDW, ILK, G4X, i965, i915GM, i915, and i8xx.

## Control Flow
- `intel_crtc_init()` iterates available pipes, optionally reorders B/C on discrete platforms, and calls `__intel_crtc_init()` per pipe.
- `__intel_crtc_init()` allocates CRTC state, creates primary/sprite/cursor planes, initializes FIFO underrun tracking, chooses DRM CRTC funcs by platform generation, registers the DRM CRTC with planes, creates optional scaling/sharpness properties, initializes color/DRRS/CRC support, adds latency QoS, and links the CRTC into `display->pipe_list`.
- `intel_pipe_update_start()` locks PSR, handles async flip event extraction, initializes vblank/color/cursor work where needed, prepares vblank evasion, grabs vblank, waits for PSR idle, disables local IRQs, and records debug timing.
- `intel_pipe_update_end()` schedules vblank workers or arms events, schedules old cursor unpin work, sends VRR/PSR push when needed, reenables IRQs, checks whether the update crossed a vblank, records debug stats, and unlocks PSR.
- Vblank on/off configures max counter, toggles DRM vblank support, traces pipe enable/disable, handles PSR notification, and flushes notification work.

## Dependencies
- Uses DRM CRTC, plane, vblank, vblank-work, atomic helper, fourcc, and print APIs.
- Depends on i915 display subsystems: atomic state, color, cursor, display IRQ, trace, DRRS, DSI, FIFO underrun, parent/vGPU, pipe CRC, planes, PSR, vblank evade, VRR, and universal plane creation.
- Uses PM QoS to reduce interrupt latency for scheduled vblank work.

## Integration Points
- Foundation for all i915 pipe objects; encoder, plane, color, watermark, and modeset code operate through CRTC state allocated here.
- Color code integrates through `intel_color_crtc_init()`, vblank color work, and DSB/vblank decisions.
- User ABI `intel_crtc_get_pipe_from_crtc_id_ioctl()` maps DRM CRTC IDs to i915 pipe numbers.
- Atomic commit code brackets register updates with `intel_pipe_update_start/end()` to avoid vblank races.

## Risks
- Vblank evasion is timing-sensitive; if updates cross the vblank boundary, the code logs atomic update failures and may cause visible artifacts.
- Local IRQ disabling creates strict latency requirements; adding work inside the critical section is risky.
- DSB updates are explicitly not expected in these start/end functions and trigger warnings.
- Pipe reordering on discrete platforms affects userspace-visible CRTC ordering and must match joiner/fused-pipe assumptions.
- CRTC allocation failure unwinds through `intel_crtc_free()`, so plane/object creation changes must preserve cleanup correctness.

## Test/Build Signals
- Build coverage verifies all generation-specific vblank functions and plane constructors are present.
- Runtime signals include DRM errors for atomic update failures, debug vblank evade histograms, tracepoints for pipe enable/update, and vblank event delivery.
- Tests should cover CRTC init on each generation family, async flips, legacy cursor updates, color vblank work, PSR/VRR interactions, vblank counter behavior, and bandwidth helper results.
