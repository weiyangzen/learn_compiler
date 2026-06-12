# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_crtc.h

## Purpose

This header defines the DPU CRTC private structures and public CRTC-facing APIs. It provides the per-CRTC runtime state, the DPU-specific atomic CRTC state, mixer mappings, frame-event infrastructure, SMMU state tracking, CRC source enumeration, and helper prototypes used by encoder, perf, and KMS code.

## Important APIs/Data Structures

- `enum dpu_crtc_client_type` distinguishes real-time and non-real-time clients.
- `enum dpu_crtc_smmu_state` and `enum dpu_crtc_smmu_state_transition_type` model SMMU attachment lifecycle.
- `enum dpu_crtc_crc_source` selects none, layer-mixer, or encoder CRC sources.
- `struct dpu_crtc_mixer` maps a virtual pipeline to LM, CTL, DSPP, and mixer op mode.
- `struct dpu_crtc_frame_event` stores deferred frame-event work.
- `struct dpu_crtc` embeds `drm_crtc` and tracks vblank events, enabled state, frame pending, worker state, current perf, and SMMU state.
- `struct dpu_crtc_state` extends `drm_crtc_state` with LM bounds, new perf, assigned mixers/CTLs, and CRC state.
- Public helpers include `dpu_crtc_vblank()`, `dpu_crtc_commit_kickoff()`, `dpu_crtc_complete_commit()`, `dpu_crtc_init()`, `dpu_crtc_get_intf_mode()`, and `dpu_crtc_frame_event_cb()`.

## Control Flow

The header itself has no runtime control flow. It defines state consumed by `dpu_crtc.c` during reset, duplicate/destroy, atomic check, begin, flush, kickoff, completion, vblank, and disable paths. The inline `dpu_crtc_frame_pending()` safely reads the atomic pending-frame counter.

## Dependencies

It includes Linux kthread support, DRM CRTC types, `dpu_kms.h`, and `dpu_core_perf.h`. It relies on DPU hardware forward declarations and constants such as `CRTC_DUAL_MIXERS`, `DPU_CRTC_FRAME_EVENT_SIZE`, and `DPU_CRTC_NAME_SIZE` from included context.

## Integration Points

`struct dpu_crtc_state::new_perf` is written by core perf and read during commit. Encoder code calls `dpu_crtc_frame_event_cb()` and vblank helpers. RM assignments are stored in `mixers` and `hw_ctls`. Plane code relies on CRTC atomic state for LM bounds and resource assignment. DRM core embeds and accesses the base `drm_crtc` and `drm_crtc_state`.

## Risks

The inline `dpu_crtc_get_client_type()` currently returns `RT_CLIENT` whenever a CRTC has state, otherwise `NRT_CLIENT`; that is simple but may not distinguish writeback/non-real-time clients precisely. Fixed array sizes such as `CRTC_DUAL_MIXERS` and `DPU_CRTC_FRAME_EVENT_SIZE` constrain topology and event buffering. State fields are shared across interrupt, worker, atomic, and commit contexts, so locking assumptions are important.

## Test/Build Signals

Build signals include successful compilation of CRTC, encoder, and perf users. Runtime signals include valid CRTC allocation, frame-pending counter transitions, correct mixer/CTL assignment in atomic state, CRC source switching, SMMU error propagation to planes, and successful CRTC init with color management and self-refresh helpers.
