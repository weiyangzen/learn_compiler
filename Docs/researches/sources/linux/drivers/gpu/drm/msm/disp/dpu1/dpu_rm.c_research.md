# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.c

## Purpose
`dpu_rm.c` implements the DPU resource manager. It turns hardware catalog entries into runtime hardware block objects, reserves display pipeline resources per CRTC, releases those reservations, allocates SSPPs for planes, and reports/debug-prints the active resource map.

## Important APIs/Data Structures
The exported APIs are `dpu_rm_init()`, `dpu_rm_reserve()`, `dpu_rm_release()`, `dpu_rm_reserve_sspp()`, `dpu_rm_release_all_sspp()`, `dpu_rm_get_assigned_resources()`, and `dpu_rm_print_state()`. The file operates on `struct dpu_rm`, `struct dpu_global_state`, `struct msm_display_topology`, and `struct dpu_rm_sspp_requirements`. Reservations are stored as CRTC object IDs in `global_state` arrays such as `mixer_to_crtc_id`, `pingpong_to_crtc_id`, `ctl_to_crtc_id`, `dsc_to_crtc_id`, `dspp_to_crtc_id`, `sspp_to_crtc_id`, and `cwb_to_crtc_id`.

## Control Flow
Initialization validates inputs, clears the manager, detects legacy CTLs, and iterates the catalog to create LM, merge_3d, pingpong, INTF, WB, CWB, CTL, DSPP, DSC, SSPP, and optional CDM hardware wrappers. Reservation starts in `dpu_rm_reserve()`, then `_dpu_rm_make_reservation()` allocates mixers plus connected pingpong/DSPP blocks, optional CWB muxes and CWB pingpongs, CTLs, DSCs, and CDM. DSC allocation enforces parity between pingpong and DSC indexes and supports paired DSC allocation for merge mode. SSPP allocation prefers DMA for simple RGB, then RGB, then VIG as requirements grow.

## Dependencies
The file depends on DPU hardware wrapper initializers from `dpu_hw_*`, topology data from `dpu_hw_catalog`, global KMS state from `dpu_kms`, encoder topology expectations from `dpu_encoder`, and tracepoints from `dpu_trace.h`.

## Integration Points
Encoders and CRTCs call reservation before programming a display pipeline and later call `dpu_rm_get_assigned_resources()` to retrieve block pointers. Plane code reserves SSPPs independently through `dpu_rm_reserve_sspp()`. Debugfs/state dumping uses `dpu_rm_print_state()`.

## Risks
Most risks are hardware-topology mismatches: bad catalog IDs become array indexes, LM peer rules can prevent split display allocation, DSC parity rules are strict, and failed partial reservations are not locally rolled back except by later release paths. CWB currently assumes dedicated `PINGPONG_CWB` resources. CDM is singleton and rejects multiple users.

## Test/Build Signals
Useful signals are successful DRM probe, atomic modeset success for single and split displays, writeback/CWB modes where available, absence of `failed to reserve hw resources` logs, and tracepoints such as `dpu_rm_reserve_lms`/`dpu_rm_reserve_ctls`. Build coverage must include the DPU driver and catalog definitions referenced by all `dpu_hw_*_init()` calls.
