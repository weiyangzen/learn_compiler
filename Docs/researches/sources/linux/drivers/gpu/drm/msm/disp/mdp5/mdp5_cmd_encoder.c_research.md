# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_cmd_encoder.c

## Purpose
`mdp5_cmd_encoder.c` implements command-mode DSI support for MDP5, mainly pingpong tearcheck programming and command-mode enable/disable sequencing.

## Important APIs/Data Structures
The public functions are `mdp5_cmd_encoder_mode_set()`, `mdp5_cmd_encoder_disable()`, and `mdp5_cmd_encoder_enable()`. Internal helpers are `pingpong_tearcheck_setup()`, `pingpong_tearcheck_enable()`, and `pingpong_tearcheck_disable()`. It uses `struct mdp5_encoder`, `struct mdp5_ctl`, `struct mdp5_interface`, and the CRTC pipeline/mixer to find the pingpong ID.

## Control Flow
Mode set configures pingpong tearcheck from the adjusted mode and then calls `mdp5_crtc_set_pipeline()`. Tearcheck setup validates `vsync_clk`, computes clocks per line from a 19.2 MHz target and mode refresh, writes sync/height/init/read-pointer/start/threshold registers, and disables autorefresh. Enable sets and enables the vsync clock, enables tearcheck, commits encoder flush bits, sends encoder state to CTL, and marks enabled. Disable disables tearcheck/clock, clears encoder state, commits encoder flush bits, and marks disabled.

## Dependencies
It depends on DSI build configuration, DRM mode helpers, `mdp5_kms.h`, common clock APIs, MDP5 pingpong register macros, and CTL/CRTC helper APIs.

## Integration Points
`mdp5_encoder.c` dispatches to these functions when the encoder interface mode is `MDP5_INTF_DSI_MODE_COMMAND`. `mdp5_crtc.c` waits for PP_DONE in command mode.

## Risks
If `vsync_clk` is missing or cannot be enabled, command-mode enable returns early and display start fails. Tearcheck uses a fallback timing source because panel interrupts are not wired, so refresh behavior depends on clock accuracy. The code is excluded when DSI support is disabled.

## Test/Build Signals
Build with `CONFIG_DRM_MSM_DSI` validates symbols. Runtime signals include successful vsync clock rate setting, no tearcheck setup errors for zero vtotal/refresh, PP_DONE completions in command mode, and clean disable without clock leaks.
