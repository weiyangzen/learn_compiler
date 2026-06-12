# Research: sources/linux/drivers/gpu/drm/rockchip/dw_hdmi_qp-rockchip.c

## Purpose
This file adapts the newer DesignWare HDMI QP bridge to Rockchip RK3576/RK3588-style HDMI controllers. It handles PHY configuration, HPD interrupt debounce, SoC-specific IOC/GRF/VO-GRF setup, FRL/TMDS selection, encoder state, and component lifecycle.

## Important APIs/data structures
`struct rockchip_hdmi_qp` stores device resources, GRF/VO-GRF regmaps, Rockchip encoder, DW HDMI QP instance, PHY, optional FRL-enable GPIO, delayed HPD work, port ID, control ops, and cached TMDS character rate. `struct rockchip_hdmi_qp_ctrl_ops` abstracts SoC-specific IO init, encoder init, and IRQ handlers. `struct rockchip_hdmi_qp_cfg` maps compatible data to port base addresses, control ops, and PHY ops.

## Control flow
Bind identifies the HDMI port by MMIO resource start, prepares DW HDMI QP platform data, creates the encoder, obtains GRF/VO-GRF, clocks, ref clock rate, FRL GPIO, PHY, and IRQs, runs SoC IO init, requests threaded HPD IRQs, initializes the encoder, binds the DW HDMI QP core, creates a bridge connector, and attaches it. Encoder atomic check configures the HDMI PHY with requested TMDS character rate and bpc, then updates Rockchip CRTC output state. Encoder enable forces TMDS by clearing the FRL GPIO and applies SoC color-depth GRF programming. HPD hard IRQs mask interrupts and wake threaded handlers, which clear/mask state and schedule debounced DRM HPD notification.

## Dependencies
The file depends on `drm/bridge/dw_hdmi_qp.h`, DRM HDMI helper state, bridge connector helpers, syscon regmaps, clocks, GPIO descriptors, HDMI PHY framework, IRQ threading, delayed workqueues, and Rockchip DRM state.

## Integration points
`rockchip_drm_drv.c` conditionally registers `dw_hdmi_qp_rockchip_pltfm_driver`. The DW HDMI QP core consumes platform IRQs, PHY ops, and reference clock rate. Rockchip CRTC state receives HDMI-A output mode and bpc. HPD changes are surfaced through `drm_helper_hpd_irq_event()`.

## Risks
FRL is explicitly disabled, so only TMDS mode is used even on hardware that may support FRL later. Port ID matching depends on hardcoded base addresses. HPD handling is split across hard IRQ, threaded IRQ, and delayed work, so mask/clear ordering matters. Atomic check caches TMDS rate and bpc; stale cache state could skip needed PHY reconfiguration if external state changed. Unbind cleans up encoder and delayed work but does not visibly call a DW HDMI QP unbind helper in this file.

## Test/build signals
Build requires `ROCKCHIP_DW_HDMI_QP`, DW HDMI QP helper, HDMI PHY, and bridge connector support. Runtime signals include successful PHY configure/power-on, HPD IRQ debounce with connector status changes, correct RK3576/RK3588 GRF/VO-GRF IO setup, accepted 8/10 bpc modes, and suspend/resume reinitializing IO plus HDMI QP core state.
