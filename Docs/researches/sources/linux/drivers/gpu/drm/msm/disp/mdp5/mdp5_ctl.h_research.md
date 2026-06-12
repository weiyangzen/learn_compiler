# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.h

## Purpose
`mdp5_ctl.h` declares the MDP5 CTL manager and CTL programming interface used by CRTCs and encoders.

## Important APIs/Data Structures
It forward-declares `struct mdp5_ctl_manager` and `struct mdp5_ctl`. Manager APIs include `mdp5_ctlm_init()`, `mdp5_ctlm_hw_reset()`, and `mdp5_ctlm_request()`. CTL APIs include `mdp5_ctl_get_ctl_id()`, `mdp5_ctl_set_pipeline()`, `mdp5_ctl_set_encoder_state()`, `mdp5_ctl_set_cursor()`, `mdp5_ctl_blend()`, flush mask helpers for LM/pipe/cursor/encoder, `mdp5_ctl_commit()`, and `mdp5_ctl_get_commit_status()`. It defines `MAX_PIPE_STAGE` and `MDP5_CTL_BLEND_OP_FLAG_BORDER_OUT`.

## Control Flow
The header defines contracts only. CRTC code prepares stage arrays, calls `mdp5_ctl_blend()`, and commits flush masks. Encoder code updates pipeline and encoder state. KMS code initializes and resets the manager.

## Dependencies
It depends on DRM device types, MDP5 KMS types, `struct mdp5_interface`, `struct mdp5_pipeline`, and pipe/stage enums provided by MDP5 headers.

## Integration Points
This is the public CTL contract between `mdp5_ctl.c`, `mdp5_crtc.c`, `mdp5_encoder.c`, command encoder code, and KMS initialization.

## Risks
Stage arrays are fixed at two pipes per stage, so callers must map source-split/right-pipe state correctly. Flush mask helpers can return zero for invalid inputs, potentially hiding missing flushes. `mdp5_ctlm_request()` exposes allocation without a corresponding release declaration here.

## Test/Build Signals
Compile success validates callsite signatures. Runtime validation is visible through correct CTL IDs in atomic state printing, successful flush commits, and no CRTC timeout warnings caused by missing flush bits.
