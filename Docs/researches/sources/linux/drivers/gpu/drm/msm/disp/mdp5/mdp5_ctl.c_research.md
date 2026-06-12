# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.c

## Purpose
`mdp5_ctl.c` manages the MDP5 CTL pool and programs CTL registers that bind interfaces, mixers, layers, cursors, flush masks, and START signals for display pipelines.

## Important APIs/Data Structures
`struct mdp5_ctl` tracks manager, ID, allocation status, encoder enabled state, accumulated flush mask, hardware lock, register offset, pending CTL trigger bits, and cursor-on state. `struct mdp5_ctl_manager` stores device, LM/CTL counts, hardware flush mask, pool lock, and CTL pool. Public APIs include `mdp5_ctlm_init()`, `mdp5_ctlm_request()`, `mdp5_ctlm_hw_reset()`, `mdp5_ctl_set_pipeline()`, `mdp5_ctl_set_encoder_state()`, `mdp5_ctl_set_cursor()`, `mdp5_ctl_blend()`, flush-mask helpers, `mdp5_ctl_commit()`, `mdp5_ctl_get_commit_status()`, and `mdp5_ctl_get_ctl_id()`.

## Control Flow
Manager init sizes the pool from hardware config and initializes locks/status. Request chooses a CTL, preferring booked CTLs for INTF1/2 and unbooked otherwise, then marks it busy. Pipeline setup programs display interface selection and CTL operation bits, including command mode, writeback line mode, and 3D pack. Blend resets layer regs, builds layer/ext masks per stage and mixer side, preserves cursor output, and records trigger bits. Commit folds pending CTL triggers, applies software flush fixes, masks unsupported bits, accumulates or writes flush masks, and sends START when required.

## Dependencies
It depends on `mdp5_kms.h`, `mdp5_ctl.h`, `mdp5_cfg.h` accessors, generated register macros, and shared MDP5 interface/mixer/pipe enums.

## Integration Points
CRTC code uses CTL for blend and flush. Encoders call CTL state/commit paths for timing engine and command/writeback starts. KMS initialization creates the CTL manager from the selected hardware config.

## Risks
There is no release API in this file, so lifetime/reuse depends on surrounding atomic state management. Wrong `flush_hw_mask` data can drop necessary flushes. Cursor and source-split combinations are restricted. CTL register offset is stored but not used by `ctl_write()`/`ctl_read()`.

## Test/Build Signals
Runtime signals include CTL pool creation, successful CTL allocation per interface, correct layer routing for zpos compositions, expected START behavior for command DSI/writeback, and flush-status bits clearing before CRTC timeouts.
