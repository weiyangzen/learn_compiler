# Research: sources/linux/drivers/gpu/drm/vc4/vc4_kms.c

## Purpose

This file implements the vc4 driver's shared KMS mode-setting logic that does not belong exclusively to planes, CRTCs, HVS, or HDMI encoders. It sets up DRM mode config, vblank support, atomic commit sequencing, global HVS channel state, PV-to-HVS muxing, CTM state, VC4 load tracking, core-clock calculation, and framebuffer creation behavior.

## Important APIs/Data Structures

- `struct vc4_ctm_state` is a DRM private object state holding the active color transformation matrix and target FIFO. It represents a hardware CTM block that can affect only one FIFO at a time on VC4/VC5.
- `struct vc4_load_tracker_state` is a DRM private object state tracking aggregate HVS cycles and memory bus load.
- `struct vc4_hvs_state` is declared in `vc4_drv.h` and managed here through `vc4->hvs_channels`; it records per-HVS-channel in-use status, load, pending commits, and desired core clock rate.
- Private object helpers initialize, duplicate, destroy, and print CTM, load tracker, and HVS channel state.
- Atomic callbacks are exposed through `vc4_mode_config_helpers` and `vc4_mode_funcs`/`vc5_mode_funcs`: `atomic_commit_setup`, `atomic_commit_tail`, `atomic_check`, `atomic_commit`, and generation-specific `fb_create`.
- `vc4_kms_load()` is the public KMS initialization entry point.

## Control Flow

- `vc4_kms_load()` enables the VC4 load tracker by default on generation 4, initializes DRM vblank support, sets max framebuffer dimensions by generation, installs mode config funcs and helper funcs, enables async page flip and zpos normalization, initializes CTM/load/HVS private objects, resets mode config, and starts connector polling.
- Atomic check first assigns/reuses HVS FIFOs in `vc4_pv_muxing_atomic_check()`. It then validates CTM limits, runs `drm_atomic_helper_check()`, updates load tracking, and computes the required HVS core clock.
- HVS FIFO assignment uses a sorted CRTC list by `hvs_output`, keeps existing assignments while CRTCs stay enabled, frees channels on disable, and assigns the first compatible free channel on enable. This avoids changing an enabled CRTC's FIFO during simple modes or page flips.
- CTM check allows only one active CRTC/FIFO at a time and rejects matrix coefficients whose absolute value exceeds what the S0.9 hardware format can approximate.
- Load tracker check subtracts old active plane loads, adds new active plane loads, optionally rejects commits over the VC4 generation-4 memory/HVS limits, and always feeds core-clock calculation.
- Core-clock check updates per-FIFO load in the HVS private state, computes the maximum COB load and aggregate pixel/HVS load, and stores the desired `core_clock_rate`.
- Commit setup stores pending CRTC commits per HVS channel so the next commit using that channel can wait for outstanding work.
- Commit tail masks underrun interrupts for touched pre-VC6 channels, waits for pending commits on old in-use channels, temporarily raises VC5 core/disp clocks for modesets, commits modeset disables, writes CTM state, commits generation-specific PV muxing, commits planes, commits modeset enables, fakes vblank where needed, marks hardware done, waits for flips, cleans up planes, and finally lowers VC5 clocks to the new steady-state rate.
- VC4 framebuffer creation preserves legacy `vc4_set_tiling_ioctl()` behavior by deriving a Broadcom T-tiled modifier from the BO when userspace did not pass modifiers.

## Dependencies

- DRM atomic, mode config, vblank, framebuffer, GEM framebuffer, format, sort, and probe-helper APIs.
- Linux clock APIs for VC5 core/disp clock min-rate management.
- `vc4_drv.h` supplies vc4 device, CRTC, encoder, HVS, private state, and generation definitions.
- `vc4_regs.h` supplies HVS muxing and CTM register bitfields.
- HVS/CRTC/plane code supplies assigned channel fields, HVS output masks, plane load estimates, and encoder type information.

## Integration Points

- `vc4_hvs.c` consumes assigned HVS channels and core clock state when programming channels and display lists.
- `vc4_crtc.c` supplies per-CRTC `hvs_available_channels`, `hvs_output`, load estimates, and calls into HVS atomic hooks.
- `vc4_plane.c` computes per-plane `hvs_load` and `membus_load` used by the load tracker.
- HDMI mode validation in `vc4_hdmi.c` depends indirectly on HVS firmware-derived flags set in `vc4_hvs.c`; this file then manages the core-clock rates needed for selected modes.
- DRM userspace observes this through atomic commit success/failure, framebuffer creation, async flips, vblank events, CTM properties, and mode limits.

## Risks

- HVS FIFO assignment is intentionally specialized to current routing trees. New CRTC/output layouts may need a stronger matching algorithm.
- Reassigning a FIFO while a CRTC is enabled can require a full disable/enable sequence. The check code tries to avoid this by preserving assignments.
- Commit tail ordering is critical: modeset disables, CTM, muxing, planes, enables, hardware-done, flip wait, and cleanup must stay compatible with DRM atomic helper expectations.
- Pending commit references in HVS channel state must be put exactly once to avoid leaks or stale waits.
- CTM hardware has a narrow S0.9 format and one-FIFO scope; relaxing validation would expose user-visible color errors.
- Load tracker limits are optional for VC4 but its computations are used for clocks on newer generations, so disabling enforcement must not remove state updates.
- VC5 core/disp clock min-rate handling depends on `hvs->max_core_rate`; bad rates can reject valid modes or underclock active scanout.

## Test/Build Signals

- Build signal: private object helpers, DRM atomic APIs, HVS state definitions, CRTC state fields, and plane load fields must remain consistent.
- Init signal: `vc4_kms_load()` should initialize vblank, mode limits, private objects, mode config reset, and polling without errors.
- Atomic signal: enabling, disabling, page flipping, and multi-display modesets should assign stable HVS channels and complete without FIFO conflicts.
- CTM signal: single-CRTC CTM commits within coefficient limits should pass; multi-CRTC CTM or over-1.0 coefficients should fail with `-EINVAL`.
- Load/clock signal: VC4 load-tracker debugfs can disable enforcement, while VC5 commits should raise clocks during modeset and lower them to the computed steady-state rate afterward.
- Legacy framebuffer signal: generation-4 framebuffer creation without explicit modifiers should still honor BO tiling state.
