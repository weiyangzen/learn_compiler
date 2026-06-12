# Research: sources/linux/drivers/gpu/drm/imx/ipuv3/ipuv3-crtc.c

## Purpose
`ipuv3-crtc.c` implements the DRM CRTC for IPUv3 display interfaces. It allocates primary/overlay planes, acquires IPU DC/DI resources, programs display timing, manages vblank IRQs/events, and enables/disables IPU display channels.

## Important APIs/Data Structures
`struct ipu_crtc` embeds `struct drm_crtc`, stores up to two `ipu_plane` pointers, IPU DC/DI handles, vblank IRQ, and pending vblank event. Important callbacks include `ipu_crtc_atomic_enable()`, `ipu_crtc_atomic_disable()`, CRTC state reset/duplicate/destroy functions for `struct imx_crtc_state`, vblank enable/disable, `ipu_irq_handler()`, `ipu_crtc_mode_fixup()`, `ipu_crtc_atomic_check()`, `ipu_crtc_atomic_flush()`, `ipu_crtc_mode_set_nofb()`, `ipu_drm_bind()`, and platform probe/remove.

## Control Flow
Component bind creates a primary IPU plane, allocates the CRTC with that plane, adds CRTC helpers, acquires DC and DI resources, optionally creates a DP foreground overlay plane, and requests the plane EOF IRQ as the CRTC vblank IRQ. Mode fixup lets the DI adjust the videomode and rejects zero sync lengths. Mode set gathers attached encoder types, chooses DI clock flags, copies bus flags/format and sync pins from `imx_crtc_state`, aligns horizontal active size to 8 pixels when needed, and programs DC/DI sync. Atomic enable turns on PRG, DC, DC channel, and DI. Atomic disable disables DC/DI, disables affected planes before removing DC clock, disables DC/PRG, turns vblank off, and sends inactive pending events. IRQ handling records vblank and delays event delivery until PRE-backed plane updates are no longer pending.

## Dependencies
The file depends on IPUv3 core APIs from `video/imx-ipu-v3.h`, DRM atomic helpers, managed DRM allocation, and local `ipuv3-plane.h` and `imx-drm.h`. It depends on plane code for IRQ lookup and pending-update checks.

## Integration Points
The CRTC consumes `imx_crtc_state` fields populated by output drivers. It binds into the `imx-drm-core.c` component master through `ipu_drm_driver`. Its plane disable sequencing coordinates with `imx_drm_atomic_commit_tail()` and `ipu_plane_disable_deferred()`.

## Risks
The CRTC requires an active primary plane for active state. Horizontal active alignment mutates front porch and may affect marginal modes. Event delivery waits on all planes in the local array; missing a plane pointer would affect flip completion behavior. Plane shutdown order is safety-critical because disabling DC clock before IDMAC disable can hang the IPU or system.

## Test/Build Signals
Build requires IPUv3 core APIs and `ipu_drm_driver` linkage into `imxdrm.o`. Runtime signals include successful DC/DI acquisition, EOF IRQ delivery, correct vblank enable/disable, stable modeset for HDMI/LVDS/TVE/parallel encoders, and safe active plane resize/format changes without IDMAC timeouts.
