# Research: sources/linux/drivers/gpu/drm/i915/display/intel_vblank.c

## Purpose
Implements i915 display vblank counters, scanout position queries, vblank timestamp support, scanline waits, active timing updates, interlace-aware mode timing helpers, and vblank evasion for atomic updates. It centralizes generation-specific scanline offsets, pixel/frame counter handling, VRR adjustments, and old i915 register-access locking rules.

## Important APIs/Data Structures
- Vblank counter APIs: `i915_get_vblank_counter()` and `g4x_get_vblank_counter()`.
- Timestamp/scanout APIs: `intel_crtc_get_vblank_timestamp()`, `intel_get_crtc_scanline()`, and internal `i915_get_crtc_scanoutpos()`.
- Timing APIs: `intel_crtc_update_active_timings()`, `intel_mode_vdisplay()`, `intel_mode_vblank_start()`, `intel_mode_vblank_end()`, `intel_mode_vtotal()`, `intel_mode_vblank_delay()`, `intel_crtc_scanline_offset()`, and `intel_crtc_vblank_length()`.
- Atomic commit helpers: `intel_pre_commit_crtc_state()`, `intel_vblank_evade_init()`, and `intel_vblank_evade()`.
- `struct intel_vblank_evade_ctx` carries the target CRTC, forbidden scanline window, vblank start, and VLV/CHV DSI workaround flag.

## Control Flow
Counter reads differ by platform. Gen3/early i915 code combines frame and pixel counters to synthesize a vblank counter, while G4x+ reads a frame-count register. Scanout position queries enter a timing-critical section with IRQs disabled and, for i915, the uncore lock held. They read either scanline counters, timestamp-derived scanline positions, or pixel counters, then convert position to DRM's negative-in-vblank convention.

Active timing updates copy the adjusted mode, optionally substitute VRR vmin/vmax timing, update DRM timestamp constants, mode flags, `vmax_vblank_start`, and scanline offset under `vblank_time_lock` plus the vblank register-access section.

Vblank evasion computes a scanline window before vblank where register updates should not start. During commit it waits on the DRM vblank waitqueue until the current scanline exits that window, with extra handling for DSB, M/N, LRR, VRR, and VLV/CHV DSI's early scanline increment.

## Dependencies
- DRM vblank core and timestamp helpers.
- Local modules for color DSB decisions, CRTC state, display register access, jiffies/time conversions, display utils, and VRR timing helpers.
- Hardware registers such as `PIPEFRAMEPIXEL`, `PIPEFRAME`, `PIPE_FRMCOUNT_G4X`, `PIPE_FRMTMSTMP`, `IVB_TIMESTAMP_CTR`, and `PIPEDSL`.
- i915-only uncore locking under `#ifdef I915`.

## Integration Points
- DRM core calls the counter and timestamp functions through CRTC vblank plumbing.
- Atomic modeset code calls vblank evasion around register updates to avoid latch races.
- Fastset and VRR paths call active timing updates to keep timestamp constants and scanline math consistent.
- TV output and some encoder modes set mode flags that alter scanline-counter selection.

## Risks
- Vblank timing is race-sensitive; reading frame/pixel/timestamp registers across a vblank boundary can yield off-by-one frames or bad timestamps.
- Scanline offsets are platform and output-type dependent, especially HSW+ HDMI, DP, VLV/CHV DSI, and newer display versions.
- The i915 uncore lock is required for old platforms with cacheline register serialization issues; removing it can hang hardware.
- VRR changes the meaning of vblank start/end and requires careful handling when a push is pending or DC balance is active.
- Vblank evasion timeout only logs a potential atomic update failure; it cannot fully prevent a late update once the timeout expires.

## Test/Build Signals
- Build failures usually involve register macros, CRTC state fields, or VRR helper prototypes.
- Runtime signals include vblank timestamp warnings, atomic update failure debug logs, pipe scanline wait timeouts, underrun or modeset timing glitches, and DRM vblank self-test failures.
- Useful coverage includes interlaced modes, HDMI vs DP scanline offsets, VRR enable/disable and seamless refresh changes, DSB color commits, VLV/CHV DSI, i965gm TV output, suspend/resume, and high-frequency atomic updates near vblank.
