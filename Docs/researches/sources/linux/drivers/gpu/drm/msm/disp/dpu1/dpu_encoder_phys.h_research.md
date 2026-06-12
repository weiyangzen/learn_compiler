# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_encoder_phys.h

## Purpose
`dpu_encoder_phys.h` defines the shared physical-encoder contract used by DPU video, command, and writeback encoders. It centralizes lifecycle operations, common state, interrupt slots, split-display role handling, kickoff wait state, and helper declarations that let the virtual encoder coordinate hardware-specific encoder implementations.

## Important APIs/Data Structures
Key enums are `dpu_enc_split_role`, `dpu_enc_enable_state`, and `dpu_intr_idx`. `struct dpu_encoder_phys_ops` is the polymorphic operations table for mode setting, enable/disable, IRQ control, kickoff/commit waits, post-kickoff handling, line/frame count queries, and writeback job hooks. `struct dpu_encoder_phys` stores parent DRM encoder pointers, DPU hardware handles (`hw_ctl`, `hw_intf`, `hw_pp`, `hw_wb`, `hw_cdm`), cached mode, split role, interrupt ids, atomic counters, and wait queues. Specialized containers `dpu_encoder_phys_cmd` and `dpu_encoder_phys_wb` extend the base for command mode and writeback.

## Control Flow
The virtual encoder calls the function pointers in `dpu_encoder_phys_ops` through a common base pointer. `dpu_encoder_phys_inc_pending()` increments CTL-start and kickoff counters before waits. `dpu_encoder_helper_get_3d_blend_mode()` derives merge-3D usage from split role, mixer count, and DSC merge topology, returning `BLEND_3D_H_ROW_INT` only for the solo dual-mixer case without DSC merge.

## Dependencies
This header depends on DRM writeback, jiffies, DPU KMS, CRTC, encoder, and hardware wrappers for INTF, WB, pingpong, CDM, CTL, top, and utility definitions. It also depends on `dpu_encoder_use_dsc_merge()` and CRTC state details to evaluate 3D blend mode.

## Integration Points
The init entry points create mode-specific physical encoders: `dpu_encoder_phys_vid_init()`, `dpu_encoder_phys_cmd_init()`, and `dpu_encoder_phys_wb_init()`. Helper declarations connect this layer to parent encoder callbacks, IRQ waiting/reporting, CWB/CDM setup, split configuration, vblank/underrun/frame-done callbacks, and common cleanup.

## Risks
The shared counters and wait queues must match IRQ behavior; a missing decrement or wrong IRQ id can wedge atomic commits. Split-role logic determines which encoder reports vblank, so incorrect role assignment can double count or suppress vblank. The inline 3D-blend helper dereferences `parent->crtc->state`, so callers need valid modeset state.

## Test/Build Signals
Build coverage comes from compiling the MSM DPU DRM driver. Runtime signals include successful video/command/writeback enable paths, no kickoff timeout reports, correct vblank delivery in split displays, and no warnings from helper users when hardware handles are absent.
