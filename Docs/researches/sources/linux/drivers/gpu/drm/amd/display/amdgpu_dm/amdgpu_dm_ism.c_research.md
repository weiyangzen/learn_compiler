# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_ism.c

## Purpose

`amdgpu_dm_ism.c` implements the AMDGPU Display Manager Idle State Manager. It is a per-CRTC finite-state machine that delays, enables, and disables DC idle optimizations and panel static-screen optimizations such as PSR1 and Replay low-Hz idle behavior based on vblank activity, cursor-update activity, timers, and recent idle history.

## Important APIs/Data Structures

- Public functions:
  - `amdgpu_dm_ism_init()`
  - `amdgpu_dm_ism_fini()`
  - `amdgpu_dm_ism_commit_event()`
  - `amdgpu_dm_ism_disable()`
  - `amdgpu_dm_ism_enable()`
- State machine helpers:
  - `dm_ism_next_state()`
  - `dm_ism_trigger_event()`
  - `dm_ism_dispatch_power_state()`
- Delay/history helpers:
  - `dm_ism_get_idle_allow_delay()`
  - `dm_ism_get_sso_delay()`
  - `dm_ism_insert_record()`
  - `dm_ism_set_last_idle_ts()`
- Work handlers:
  - `dm_ism_delayed_work_func()`
  - `dm_ism_sso_delayed_work_func()`

The implementation uses `struct amdgpu_dm_ism`, `struct amdgpu_dm_ism_config`, `struct amdgpu_dm_ism_record`, and the state/event enums defined in the header.

## Control Flow

`amdgpu_dm_ism_commit_event()` is the central entry point. It requires `dm->dc_lock`, gets the current CRTC state, attempts a state transition for the incoming event, traces the transition, and dispatches side effects. Dispatch may return an immediate follow-up event, so the function loops until no immediate event remains.

The FSM moves between full-power, hysteresis, optimized-idle, optimized-idle-with-SSO, busy, and timer-aborted states. Enter-idle requests normally move to hysteresis waiting; timer expiration moves to optimized idle; a second SSO timer can move to optimized idle SSO. Cursor updates and exit-idle requests abort or leave optimized states.

`dm_ism_get_idle_allow_delay()` computes a hysteresis delay in nanoseconds from stream frame time and recent idle records. If recent short idle periods exceed the configured threshold, it delays idle entry by a configured number of frames. `dm_ism_get_sso_delay()` computes the static-screen optimization delay from frame time and `sso_num_frames`.

`dm_ism_dispatch_power_state()` cancels work when leaving hysteresis/idle states, records idle durations, enables or disables DC idle optimizations through `dc_allow_idle_optimizations()`, posts surface updates when allowing hardware-wide idle, and calls `amdgpu_dm_crtc_set_panel_sr_feature()` to control panel SR behavior.

Disable/enable APIs walk all CRTCs. Disable synchronously disables delayed work, requests exit idle, and leaves the FSM in full-power running. Enable re-enables delayed work.

## Dependencies

The file depends on DRM vblank types, AMDGPU CRTC/DM objects, DC stream timing, DC idle optimization APIs, panel self-refresh control, workqueues, `ktime_get_ns()`, and AMDGPU DM tracing.

It assumes transitions are called while `dm->dc_lock` is held and asserts that `dm->dc` is valid.

## Integration Points

- CRTC/vblank and commit paths call `amdgpu_dm_ism_commit_event()` when entering/exiting idle eligibility or cursor update sections.
- Panel self-refresh integration occurs through `amdgpu_dm_crtc_set_panel_sr_feature()`.
- Hardware-wide idle integration occurs through `dc_post_update_surfaces_to_stream()` and `dc_allow_idle_optimizations()`.
- Tracepoints `trace_amdgpu_dm_ism_event()` and `trace_amdgpu_dm_ism_commit()` expose state transitions and commit decisions.

## Risks

- Frame-time calculations divide by `stream->timing.pix_clk_100hz`; callers rely on valid stream timing.
- Delayed work callbacks reacquire `dc_lock`; disable/fini paths must cancel or disable work synchronously to avoid use-after-free or stale DC access.
- State transitions that are not explicitly modeled are ignored, which is intentional but can hide missed events if callers expect a transition.
- Idle-history filtering depends on correct timestamp recording when leaving optimized states; missed exits can skew future hysteresis decisions.
- `dm->active_vblank_irq_count` gates hardware-wide idle, so incorrect accounting elsewhere can block or prematurely allow idle optimizations.

## Test/Build Signals

- Build signal includes successful use of workqueue APIs, tracepoints, and CRTC/DC symbols.
- Runtime validation should trace transitions for enter-idle, timer-elapsed, SSO-timer-elapsed, exit-idle, and cursor-update events.
- Power tests should compare idle entry timing with configured frame thresholds and verify SSO delay behavior.
- Suspend/disable tests should ensure delayed work is stopped and the state returns to full power.
