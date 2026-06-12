# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_crtc.c

## Purpose
`mdp5_crtc.c` implements MDP5 CRTC behavior: mixer assignment, blend programming, atomic checking, flush/start sequencing, vblank and PP_DONE waits, legacy LM cursor support, and CRTC state handling.

## Important APIs/Data Structures
`struct mdp5_crtc` embeds `drm_crtc` and tracks ID, enabled state, LM/cursor locks, pending events, flush mask, pending bits, flip work, vblank/error/PP_DONE IRQs, completion, and cursor state. Public APIs include `mdp5_crtc_vblank()`, `mdp5_crtc_set_pipeline()`, `mdp5_crtc_get_ctl()`, `mdp5_crtc_get_mixer()`, `mdp5_crtc_get_pipeline()`, `mdp5_crtc_wait_for_commit_done()`, and `mdp5_crtc_init()`.

## Control Flow
Atomic check collects visible planes, detects command-mode dirtyfb needs, determines whether a right mixer is needed for source split or mode width, assigns/release mixers, sets IRQ masks, sorts planes by normalized zpos, chooses base/border start stage, and assigns mixer stages. Atomic flush stores events, programs blend state, prepares PP_DONE completion for command mode, commits all plane/LM flush bits through CTL, updates IRQ masks, and requests vblank completion. Enable/disable manage runtime PM, vblank state, error/PP_DONE IRQ registration, mode programming, and cursor restoration.

## Dependencies
It depends on DRM atomic/blend/mode/flip/vblank helpers, `mdp5_kms.h`, MSM GEM IOVA helpers, MDP5 CTL/mixer/plane functions, and encoder line/frame counters.

## Integration Points
`mdp5_encoder.c` seeds CRTC state with CTL and interface data during atomic check. `mdp5_ctl.c` performs flush and blend register updates. MDP5 IRQ dispatch calls `mdp5_crtc_vblank()`, and KMS wait paths call `mdp5_crtc_wait_for_commit_done()`.

## Risks
Stage assignment is sensitive to plane count, zpos, cursor ordering, and right-mixer source split. Legacy LM cursor is rejected with right mixers and deprecated when cursor planes exist. Flush completion has 50 ms timeouts. Mode-set defer/start coordination depends on encoder atomic check setting `defer_start`.

## Test/Build Signals
Signals include successful atomic checks across single and source-split modes, no `too many planes` errors for supported compositions, page-flip events delivered at vblank, PP_DONE completion in command mode, cursor BO unpin work completing, and no flush timeout warnings.
