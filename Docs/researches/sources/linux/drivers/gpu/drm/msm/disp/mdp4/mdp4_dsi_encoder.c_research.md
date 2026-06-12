# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp4/mdp4_dsi_encoder.c

## Purpose
`mdp4_dsi_encoder.c` provides the MDP4 DSI encoder helper implementation when `CONFIG_DRM_MSM_DSI` is enabled.

## Important APIs/Data Structures
`struct mdp4_dsi_encoder` embeds `drm_encoder`, stores an optional panel pointer, and tracks enable state. `mdp4_dsi_encoder_init()` allocates the encoder and installs helper callbacks. The mode, enable, and disable helpers program MDP4 DSI timing and enable registers.

## Control Flow
Mode set computes DSI hsync/vsync timing values from the adjusted DRM mode, applies sync polarity flags, clears active-window overrides, sets underflow recovery color, and writes DSI timing registers. Enable programs CRTC DMA pack/dither config, routes the CRTC to `INTF_DSI_VIDEO`, sets `REG_MDP4_DSI_ENABLE`, and marks the encoder enabled. Disable clears enable, waits for primary vsync so disable latches before the connector source is shut down, and marks disabled.

## Dependencies
The implementation depends on `mdp4_kms.h`, DRM encoder helpers, MDP4 register macros, and the shared MDP IRQ wait helper.

## Integration Points
`mdp4_kms.c` calls `mdp4_dsi_encoder_init()` when DSI is present and then `msm_dsi_modeset_init()` attaches the DSI bridge/connector. The encoder programs CRTC routing through `mdp4_crtc_set_config()` and `mdp4_crtc_set_intf()`.

## Risks
The file only exists under `CONFIG_DRM_MSM_DSI`; the header fallback returns `-ENODEV` otherwise. DSI command mode is not handled here; routing is hard-coded to video mode. Timing assumptions include zero hsync skew and no panel-specific data-enable polarity.

## Test/Build Signals
Build with DSI enabled should compile the encoder and with DSI disabled should use the header stub. Runtime signals include correct DSI mode timing, successful primary-vsync wait on disable, and no underflow recovery logs after enable.
