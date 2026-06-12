# Research: sources/linux/drivers/gpu/drm/i915/display/intel_psr.h

## Purpose

`intel_psr.h` is the public interface for i915 display Panel Self Refresh and Panel Replay support. It declares the functions used by connector probing, atomic modeset, frontbuffer tracking, interrupt handling, power-management notifications, debugfs, and selective-fetch programming.

## Important APIs/data structures

- `CAN_PANEL_REPLAY(intel_dp)` checks both sink and source Panel Replay support bits in `intel_dp->psr`.
- Capability/setup APIs: `intel_encoder_can_psr()`, `intel_psr_needs_aux_io_power()`, `intel_psr_init_dpcd()`, `intel_psr_init()`, and `intel_psr_panel_replay_enable_sink()`.
- Atomic-state APIs: `intel_psr_compute_config()`, `intel_psr_compute_config_late()`, `intel_psr_get_config()`, `intel_psr_pre_plane_update()`, `intel_psr_post_plane_update()`, `intel_psr_disable()`, and `intel_psr_min_guardband()`.
- Runtime tracking APIs: `intel_psr_invalidate()`, `intel_psr_flush()`, `intel_psr_pause()`, `intel_psr_resume()`, `intel_psr_enabled()`, and `intel_psr_link_ok()`.
- Selective update APIs: `intel_psr2_sel_fetch_update()`, `intel_psr2_program_trans_man_trk_ctl()`, `intel_psr2_panic_force_full_update()`, and `intel_psr_trigger_frame_change_event()`.
- Synchronization/debug/power APIs: lock/unlock helpers, wait-for-idle helpers, IRQ/short-pulse handlers, debugfs registration, ALPM queries, vblank/DC notification hooks, and context-latency helpers.

## Control flow

The header exposes the lifecycle expected by the display driver: initialize DPCD capabilities, initialize per-DP PSR state, compute atomic PSR flags, wait/lock around sensitive pipe updates, update selective-fetch state, enable or disable in pre/post plane hooks, respond to frontbuffer activity, and handle error notifications. Consumers use the prototypes without depending on `intel_psr.c` internals.

## Dependencies

The header only includes `<linux/types.h>` and forward-declares DRM/i915 structures, keeping include fan-out low. It depends conceptually on `struct intel_dp`, `struct intel_crtc_state`, `struct intel_atomic_state`, `struct intel_dsb`, and frontbuffer origin types defined elsewhere.

## Integration points

- Display encoder and connector initialization use the capability and init functions.
- Atomic commit code uses compute, lock, wait, pre/post update, selective-fetch, and disable helpers.
- Frontbuffer tracking uses invalidate/flush callbacks.
- IRQ and HPD paths use `intel_psr_irq_handler()` and `intel_psr_short_pulse()`.
- Debugfs setup calls the registration helpers.
- Power-management paths call vblank, DC5/DC6, and ALPM helper functions.

## Risks

- The API surface is broad and stateful; callers must honor ordering and locking assumptions documented in `intel_psr.c`.
- `CAN_PANEL_REPLAY()` is a macro over mutable runtime state and should only be used where `intel_dp` state is initialized.
- Several functions take `const struct intel_crtc_state *` but still rely on associated encoder masks and runtime `intel_dp->psr` state.

## Test/build signals

- Header changes should be caught by i915 display builds across files that include this interface.
- Runtime signals come from successful atomic commits, PSR debugfs files, frontbuffer tracking, and HPD/IRQ handling using these declarations.
