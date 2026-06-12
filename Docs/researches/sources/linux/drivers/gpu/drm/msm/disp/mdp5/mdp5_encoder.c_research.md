# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_encoder.c

## Purpose
`mdp5_encoder.c` implements generic MDP5 encoder behavior for video-mode interfaces and dispatches command-mode DSI work to `mdp5_cmd_encoder.c`.

## Important APIs/Data Structures
The file operates on `struct mdp5_encoder`, which owns a DRM encoder, CTL pointer, interface pointer, interface lock, and enabled state. Public APIs are `mdp5_encoder_get_linecount()`, `mdp5_encoder_get_framecount()`, `mdp5_encoder_set_intf_mode()`, and `mdp5_encoder_init()`.

## Control Flow
Video mode set computes interface timing from the adjusted mode, applies sync polarity except for DSI, selects panel format from connector bpc, handles eDP display window offsets, writes INTF timing/polarity/panel format/frame-line count registers under `intf_lock`, and calls `mdp5_crtc_set_pipeline()`. Video enable turns on timing engine, commits encoder flush bits, sets CTL encoder state, and marks enabled. Video disable clears timing engine, commits, waits for vblank latch, and marks disabled. Generic helpers dispatch to command-mode functions when interface mode is DSI command. Atomic check stores CTL/interface into CRTC state and sets `defer_start` for modesets.

## Dependencies
It depends on DRM encoder helpers, `mdp5_kms.h`, MDP5 CTL/CRTC helper APIs, and generated INTF registers.

## Integration Points
KMS code creates encoders with a selected interface and CTL. CRTC code later consumes the CTL/interface placed in `mdp5_crtc_state`. Command-mode DSI uses the sibling command encoder implementation.

## Risks
Enable explicitly calls mode_set from encoder enable because the code comments question the sequence. Clocking and bridge state are outside this file, so timing-engine changes must align with connector/bridge ordering. DSI sync polarity is forced active-high. Atomic modeset defer/start coordination is subtle.

## Test/Build Signals
Signals include correct INTF timing register programming, vblank/frame counters incrementing, successful video-mode enable/disable with vblank wait, command-mode dispatch when requested, and no missed START/flush events during full modesets.
