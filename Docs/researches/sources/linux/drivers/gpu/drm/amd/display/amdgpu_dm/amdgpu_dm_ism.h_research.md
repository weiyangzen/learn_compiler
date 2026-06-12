# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_ism.h

## Purpose

`amdgpu_dm_ism.h` defines the public types and functions for AMDGPU DM's Idle State Manager. It describes the finite-state machine states/events, tuning configuration, idle-history record format, per-CRTC state container, and lifecycle/event APIs.

## Important APIs/Data Structures

- `enum amdgpu_dm_ism_state` lists states:
  - full-power running/busy;
  - hysteresis waiting/busy;
  - optimized idle;
  - optimized idle with SSO;
  - timer aborted.
- `enum amdgpu_dm_ism_event` lists events:
  - immediate internal transition;
  - enter/exit idle requests;
  - begin/end cursor update;
  - idle timer elapsed;
  - SSO timer elapsed.
- `struct amdgpu_dm_ism_config` holds frame-count based filtering and delay knobs.
- `struct amdgpu_dm_ism_record` stores idle-entry timestamp and idle duration.
- `struct amdgpu_dm_ism` stores config, current/previous state, idle-history ring, and two delayed work items.
- `ism_to_amdgpu_crtc()` maps the embedded ISM object back to its parent `amdgpu_crtc`.
- Public functions initialize, finalize, enable, disable, and commit events to the FSM.

## Control Flow

The header encodes state/event pairing with `STATE_EVENT(state, event)`, used by the implementation to switch on transitions. Runtime control flow is handled in `amdgpu_dm_ism.c`; this header establishes that each CRTC owns an `amdgpu_dm_ism` object and external code drives it by committing events.

## Dependencies

The header depends on Linux workqueue types and forward declares `struct amdgpu_crtc` and `struct amdgpu_display_manager`. It intentionally avoids including heavier AMDGPU/DRM headers.

## Integration Points

- `struct amdgpu_crtc` embeds `struct amdgpu_dm_ism`, enabling `ism_to_amdgpu_crtc()`.
- DM initialization supplies an `amdgpu_dm_ism_config` to `amdgpu_dm_ism_init()`.
- Commit/vblank/cursor paths call `amdgpu_dm_ism_commit_event()`.
- Display-manager suspend, teardown, or global power transitions can call disable/enable/fini.

## Risks

- `AMDGPU_DM_IDLE_HIST_LEN` fixes history at 16 records; configuration values above this are clamped by implementation.
- The container macro requires the `amdgpu_crtc` embedding layout to remain valid.
- Config comments define zero as disabling relevant filtering/delay behavior; callers must initialize all fields deliberately.
- Delayed work members require proper init/fini and must not be copied after initialization.

## Test/Build Signals

- Build signal is successful inclusion in CRTC/DM code without circular dependencies.
- Runtime signal is correct ISM initialization for each CRTC and stable delayed-work lifecycle through enable, disable, and fini.
